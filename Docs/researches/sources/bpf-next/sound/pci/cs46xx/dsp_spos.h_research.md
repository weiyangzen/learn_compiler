# Research: sources/bpf-next/sound/pci/cs46xx/dsp_spos.h

Source group: `group-004241-e26350dfd8ab`
Grouped report: `Docs/researches/groups/group-004241-e26350dfd8ab_research.md`

## `sources/bpf-next/sound/pci/cs46xx/dsp_spos.h`
- Purpose: new-DSP-only constants and helper inlines for DSP memory maps, SCB/task addresses, fixed field offsets, `rsConfig` bitfields, SP-only register addresses, and common SCB update/volume-write operations.
- Important symbols/configuration: defines DSP region sizes/offsets, sample-buffer addresses (`MIX_SAMPLE_BUF*`, `SPDIFI_IP_OUTPUT_BUFFER1`, etc.), SCB base addresses (`TIMINGMASTER_SCB_ADDR`, `HFG_TREE_SCB`, `SPIOWRITE_SCB_ADDR`, etc.), field offsets like `SCBsubListPtr`/`SCBVolumeCtrl`, and `RSCONFIG_*` bit encodings.
- Key helpers: `_wrap_all_bits()` bit-reverses IEC958 status bytes into the DSP’s expected layout; `cs46xx_dsp_spos_update_scb()` writes next/sublist pointers back into DSP memory; `cs46xx_dsp_scb_set_volume()` updates both current and target volume dwords for a stream SCB.
- Dependencies/integration: included by both `cs46xx_lib.c` and `dsp_spos.c`; its constants are tightly coupled to the struct layouts in `cs46xx_dsp_scb_types.h` and to the hard-coded addresses in SPOS initialization code.
- Risks: everything here is ABI-critical and magic-number-heavy; there is no validation that the firmware image actually matches these addresses, offsets, or register assignments; the whole header is hidden behind `CONFIG_SND_CS46XX_NEW_DSP`.
- Study notes: use this header as the decoding key when reading raw DSP-memory writes in the implementation. Most seemingly opaque constants in `cs46xx_lib.c` and `dsp_spos.c` become understandable once mapped back to these address and offset definitions.
