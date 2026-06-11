# Research: sources/bpf-next/sound/soc/fsl/fsl_easrc.h

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_easrc.h`
- Purpose: register map, bitfield encoders, firmware blob ABI, and private runtime structures for the eASRC driver.
- Important symbols/config: `REG_EASRC_*` address macros; `EASRC_CC/CCE1/CCE2/...` field encoders; firmware ABI structs `asrc_firmware_hdr`, `interp_params`, `prefil_params`; runtime structs `fsl_easrc_data_fmt`, `fsl_easrc_io_params`, `fsl_easrc_ctx_priv`, `fsl_easrc_priv`.
- Dependencies/integration: included by `fsl_easrc.c`; also depends on `fsl_asrc_common.h` types and ALSA format enums. The packed firmware structs are directly cast onto firmware bytes, so this header effectively defines the on-disk coefficient format.
- Risks/study notes: the ABI is layout-sensitive because of `__packed__` and direct casting; constants like `PREFILTER_MEM_LEN`, tap counts, and width enums are central to the memory-allocation math in the C file; `EASRC_IRQC_OERM(v)` references `EASRC_IEQC_OERM_MASK`, which looks like a typo/bug in the macro set.
