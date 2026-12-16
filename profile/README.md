# tterraz-vibe-audio

Free, vibe-coded audio plugins for Windows and Linux (VST3, CLAP, LV2): effects built around a
classic open-source algorithm, with what a modern mixing or mastering tool needs around it, a
spectral delay, a stereo widener and a kick generator.

| | Plugin | What it does | Download |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/brimstone_maximizer/master/doc/captures/capture_interface.png" width="220" alt="Brimstone Maximizer"> | <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/brimstone_maximizer/master/doc/logo/logo_64.png" width="40" alt=""><br>**[Brimstone Maximizer](https://github.com/tterraz-vibe-audio/brimstone_maximizer)** | Brutal peak maximizer after Steve Harris' *Barry's Satan Maximiser*: ceiling, hard or soft clipper, oversampling, delta listening, loudness-matched comparison. | [Latest release](https://github.com/tterraz-vibe-audio/brimstone_maximizer/releases/latest) |
| <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/tinplate_reverb/master/doc/captures/capture_interface.png" width="220" alt="Tinplate Reverb"> | <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/tinplate_reverb/master/doc/logo/logo_64.png" width="40" alt=""><br>**[Tinplate Reverb](https://github.com/tterraz-vibe-audio/tinplate_reverb)** | Plate reverb after *PlateX2* of Tim Goetze's CAPS (Dattorro's plate): two plates in parallel, pre-delay, modulation, freeze, ducking, tails up to 10 s. | [Latest release](https://github.com/tterraz-vibe-audio/tinplate_reverb/releases/latest) |
| <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/noise_padifier/master/doc/captures/capture_dusk.png" width="220" alt="Noise Padifier"> | <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/noise_padifier/master/doc/logo/logo_64.png" width="40" alt=""><br>**[Noise Padifier](https://github.com/tterraz-vibe-audio/noise_padifier)** | Pad effect: the input is convolved with shaped noise (0.1 to 30 s), so every note is smeared into a pad while keeping its timbre. | [Latest release](https://github.com/tterraz-vibe-audio/noise_padifier/releases/latest) |
| <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/spectrolite_delay/master/doc/captures/schiller_rain.png" width="220" alt="Spectrolite Delay"> | <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/spectrolite_delay/master/doc/logo/logo_64.png" width="40" alt=""><br>**[Spectrolite Delay](https://github.com/tterraz-vibe-audio/spectrolite_delay)** | Spectral delay: the delay, feedback, level, diffusion and pan of the echoes are curves drawn over the frequency, heard exactly (one impulse response, played by convolution): echoes that fall from the highs to the lows, bands on the tempo, dispersion zaps, clean bass under a spectral reverb. | [Latest release](https://github.com/tterraz-vibe-audio/spectrolite_delay/releases/latest) |
| <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/damascus_widener/master/doc/captures/etched.png" width="220" alt="Damascus Widener"> | <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/damascus_widener/master/doc/logo/logo_64.png" width="40" alt=""><br>**[Damascus Widener](https://github.com/tterraz-vibe-audio/damascus_widener)** | Mono-compatible stereo widener: the mids and highs, their phase spread by allpass filters, are added to the left and subtracted from the right, so the mono sum stays the input's; lows kept in the centre, mono bass, response and correlation displays. | [Latest release](https://github.com/tterraz-vibe-audio/damascus_widener/releases/latest) |
| <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/thumpsten/master/doc/captures/forge_euphoric.png" width="220" alt="Thumpsten"> | <img src="https://raw.githubusercontent.com/tterraz-vibe-audio/thumpsten/master/doc/logo/logo_64.png" width="40" alt=""><br>**[Thumpsten](https://github.com/tterraz-vibe-audio/thumpsten)** | Kick generator for hardstyle and its neighbours: sine, triangle, saw or square body with pitch drop, punch (oscillator or WAV), three distortion stages with filters, resonant sweep, click, clean sub, stereo width, envelopes drawn on the kick, looped preview at the host's tempo; instrument and standalone program. | [Latest release](https://github.com/tterraz-vibe-audio/thumpsten/releases/latest) |

## Tools

- **[flp2ardour](https://github.com/tterraz-vibe-audio/flp2ardour)**: converts an FL Studio 21
  project into an Ardour session, with free plugins in place of FL's native effects (tracks,
  samples, MIDI, mixer, automation, VST3 settings). Python script, Windows and Linux.

## Common ground (plugins)

- Built with [DPF](https://github.com/DISTRHO/DPF); same layout across the plugins.
- Factory presets, two colour themes; user presets and A/B comparison in most of them.
- Windows installer and a user manual (PDF) shipped with each release.

## Install

- **Windows**: run the `…-setup.exe` of the release (VST3, optional CLAP and manual; Thumpsten also
  installs its standalone program).
- **Linux**: unpack the `…-linux-x86_64.tar.gz` and copy the `.vst3`, `.clap` or `.lv2` bundle to
  `~/.vst3/`, `~/.clap/` or `~/.lv2/`.

## License and credits

Brimstone Maximizer is under GPL 2 (like the original swh-plugins code), Tinplate Reverb, Noise
Padifier, Spectrolite Delay, Damascus Widener, Thumpsten and flp2ardour under GPL 3. Original algorithms by Steve Harris (swh-plugins), Tim Goetze (CAPS) and Jon
Dattorro. Thanks to the DPF authors.

Personal projects, developed with [Claude Code](https://claude.com/claude-code). Bug reports and
feedback are welcome in the *Issues* of each repository.
