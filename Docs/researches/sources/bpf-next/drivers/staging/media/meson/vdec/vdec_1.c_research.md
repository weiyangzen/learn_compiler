# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec_1.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_1.c`
- Purpose: hardware-block backend for the legacy `VDEC_1` engine used by MPEG/H.264-class codecs. It powers the block on/off, configures VIFIFO, loads microcode, optionally hands extra firmware bytes to the codec backend, and enables the firmware CPU/mailbox.
- Important symbols/config: AO power/isolation bits (`GEN_PWR_VDEC_1*`), `MC_SIZE` firmware DMA size, `vdec_1_load_firmware()`, `vdec_1_stbuf_power_up()`, and exported `vdec_1_ops`.
- Dependencies/integration: consumes clocks, AO syscon/regmap, DOS registers, and per-codec `load_extended_firmware()` / `start()` hooks.
- Risks: `vdec_1_load_firmware()` collapses all firmware request failures to `-EINVAL`, losing error detail. `mc_addr`/`mc_addr_map` are function-static even though they are used like locals. Firmware DMA wait is a busy poll with a fixed countdown.
- Study notes: this is the bridge between generic session setup and firmware-specific codec startup; most codec logic starts only after `vdec_1` has loaded and launched the microcode.
