# Research: sources/bpf-next/sound/soc/intel/boards/bytcht_nocodec.c

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/bytcht_nocodec.c`
- **Purpose:** Minimal Baytrail/Cherrytrail “no codec” machine driver for MinnowBoard/UP-style boards where SSP2 signals are exposed externally instead of managed through an onboard codec.
- **Important symbols/config:** DAPM only models `Mic` and `Speaker`; `codec_fixup()` forces 48 kHz stereo 24-bit and converts default SSP2 TDM to 2-channel I2S; FE startup constrains rate to 48 kHz.
- **Dependencies:** Only ASoC core plus Atom SST FE naming/indexes; no codec headers, no ACPI HID fixups, no jack logic.
- **Integration role:** Provides an ASoC card so external I2S traffic can be routed through SST/ASoC infrastructure even without a codec component.
- **Risks:** Because there is no codec-side control, the route names (`codec_out0`, `codec_in0`, etc.) are purely interface placeholders; mismatched expectations in topology/firmware would fail at runtime. `ignore_suspend` on all links keeps audio path exposed across suspend.
- **Study notes:** This is the simplest file in the set and a good baseline for distinguishing generic Atom DPCM plumbing from codec-specific logic.
