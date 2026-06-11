# Research: sources/bpf-next/include/linux/mfd/madera/pdata.h

Source group: `group-003776-cc84102df85f`
Grouped report: `Docs/researches/groups/group-003776-cc84102df85f_research.md`

## `sources/bpf-next/include/linux/mfd/madera/pdata.h`
- Purpose: board/platform configuration interface for Madera codecs.
- Important symbols: `struct madera_pdata` containing reset GPIO, LDO1/MICVDD regulator pdata, primary IRQ flags, GPIO base, `pinctrl_map` array for GPIO configs, general-purpose switch (`gpsw`) settings, and nested `madera_codec_pdata`.
- Dependencies: Arizona regulator pdata headers, `regulator/machine.h`, `sound/madera-pdata.h`, plus forward declarations for `gpio_desc` and `pinctrl_map`.
- Integration role: populated by firmware/platform glue before codec/MFD initialization so core code can configure rails, reset, pin muxing, and codec-specific policy.
- Risks/study notes: `gpio_configs` references pinctrl mappings by pointer, so storage lifetime must outlive probe; `gpsw` values are raw datasheet field encodings, not abstract enums, which makes board mistakes easy.
