# Research: sources/bpf-next/sound/isa/sb/sb16_main.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/sb/sb16_main.c`
Purpose: low-level SB16 PCM engine: open/prepare/trigger/pointer ops, dual-DMA allocation policy, interrupt handler, and optional CSP integration for encoded formats/QSound.

Important symbols/config:
- `snd_sb16_csp_*` helpers are compiled only under `CONFIG_SND_SB16_CSP`; they opportunistically acquire/start CSP during PCM prepare/open.
- `snd_sb16_setup_rate()` programs both input/output sample-rate registers unless `SB_RATE_LOCK` is active.
- Playback/capture ops select 8-bit vs 16-bit DMA paths from `chip->mode`, program ISA DMA via `snd_dma_program`, and issue DSP auto-init commands (`SB_DSP4_OUT16_AI`, `SB_DSP4_IN8_AI`, etc.).
- Mixer control `"16-bit DMA Allocation"` is implemented by `snd_sb16_dma_control_*` to pin the scarce 16-bit DMA to playback or capture.

Dependencies/integration:
- Exported functions `snd_sb16dsp_pcm`, `snd_sb16dsp_get_pcm_ops`, `snd_sb16dsp_configure`, `snd_sb16dsp_interrupt` are reused by the top-level driver.
- Uses common `struct snd_sb` state from `sb_common.c` and mixer register helpers from `sb_mixer.c`.
- Interrupt handler fan-outs to PCM period elapsed, CSP QSound updates, MIDI callback, and DSP ACKs.

Risks/study notes:
- Full-duplex behavior is constrained by SB16 hardware; the comments explain why mode ownership and DMA assignment are awkward.
- Stop-trigger paths re-enable the opposite DMA stream on some DSP4 revisions as a hardware workaround; this is subtle and easy to regress.
- `chip->mode` is a dense bitfield driving almost every decision; understanding mode transitions is prerequisite to changing this file safely.
- CSP only augments supported formats when 16-bit DMA path is available; there is implicit coupling between codec support and DMA mode.
