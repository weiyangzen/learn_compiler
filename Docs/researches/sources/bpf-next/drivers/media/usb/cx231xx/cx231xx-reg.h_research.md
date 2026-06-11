# Research: sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-reg.h

Source group: `group-002246-e1ea7a440301`
Grouped report: `Docs/researches/groups/group-002246-e1ea7a440301_research.md`

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-reg.h`
- Purpose: register map and bitmask catalog for Conexant `cx23100/101/102` blocks: host/control, AFE, video decoder, VBI, audio/DIF, DPLL, demod-related controls, plus format/input enumerations.
- Important symbols: SAV/EAV/VBI sync markers (`SAV_ACTIVE_VIDEO_FIELD1`, `SAV_VBI_FIELD2`, etc.) feed the line parsers in `cx231xx-video.c` and `cx231xx-vbi.c`; status bits like `FLD_VPRES`/`FLD_HLOCK` are read by input-status IOCTL code; late-file enums map hardware encodings (`VID_FMT_*`, `INPUT_MODE_*`, `OUT_MODE_*`, `PHASE_INC_*`).
- Dependencies/integration: included by `cx231xx.h`, so these macros become the common hardware ABI for the whole cx231xx driver family.
- Risks: macro namespace is extremely broad and flat; there are intentional aliases/redefinitions (`AFE_CTRL`/`AFE_CTRL_C2HH_SRC_CTRL`, `VERSION`/`CHIP_VERSION`, `DIG_PLL_CTL*`/`DPLL_CTRL*`, multiple “Cx231xx redefine” comments), which makes misuse or wrong-block access easy.
- Study notes: the file is grouped by hardware block and register address range; the most immediately used subset in this prompt is the SAV/EAV codes and `GEN_STAT`/`FLD_*` video-status bits.
