# Research: sources/bpf-next/drivers/firmware/cirrus/cs_dsp.c

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/cirrus/cs_dsp.c`
- Purpose: main Cirrus DSP firmware runtime: parses WMFW/WMDR binaries, maps DSP memory regions, creates coefficient controls, manages power/run/stop lifecycles, and handles bus error/watchdog/debug flows for ADSP1, ADSP2, and HALO.
- Important symbols: per-core vtables in `struct cs_dsp_ops`; memory mapping helpers `cs_dsp_region_to_reg()` / `cs_dsp_halo_region_to_reg()`; firmware loaders `cs_dsp_load()` and `cs_dsp_load_coeff()`; control APIs `cs_dsp_coeff_*`; lifecycle APIs `cs_dsp_*_init()`, `cs_dsp_power_up()`, `cs_dsp_run()`, `cs_dsp_stop()`, `cs_dsp_power_down()`; parser/building helpers for algorithms, controls, packed data chunks, and write sequences.
- Dependencies/integration: built on regmap, firmware blobs (`wmfw.h`), debugfs, client callback hooks, and optional KUnit stubs; exported in namespace `FW_CS_DSP` for codec/firmware clients to initialize DSP instances and interact with controls.
- Risks/study notes: binary parsing is dense and endian/overflow sensitive, especially old/new WMFW and coefficient formats; control behavior depends on subtle flag combinations (`VOLATILE`, `READABLE`, `WRITEABLE`, `SYS`); HALO packed/unpacked memory aliasing and ADSP revision-specific ops are central to address math; write-sequence and acked-control paths are ABI-relevant because they encode/decode firmware-defined binary protocols.
