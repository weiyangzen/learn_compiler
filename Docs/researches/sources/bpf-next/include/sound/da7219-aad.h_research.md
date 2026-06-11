# Research: sources/bpf-next/include/sound/da7219-aad.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/da7219-aad.h`
- Purpose: platform-data header for the `DA7219` accessory/headset detection (AAD) block.
- Important symbols/configuration: enums for micbias pulse level, button timing, mic-detect threshold, jack insert/remove debounce, detect polarity/rate, button averaging, ADC repeat count; `struct da7219_aad_pdata` containing IRQ, thresholds, and tunables.
- Dependencies: uses `u32` and `u8`.
- Integration role: provides board-tuned headset/button-detect parameters to the AAD subdriver.
- Risks: threshold fields (`a_d_btn_thr`, `d_b_btn_thr`, etc.) are raw byte values without local validation here. The driver must interpret them correctly.
- Study notes: this header is tuning-heavy; it matters most for headset UX and interrupt behavior, not audio streaming.
