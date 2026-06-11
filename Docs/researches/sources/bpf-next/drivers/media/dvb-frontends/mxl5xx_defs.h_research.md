# Research: sources/bpf-next/drivers/media/dvb-frontends/mxl5xx_defs.h

Source group: `group-002119-92436004e0fa`
Grouped report: `Docs/researches/groups/group-002119-92436004e0fa_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mxl5xx_defs.h`
Defines the firmware-command ABI, device enums, MBIN firmware container layout, TS/MPEG output enums, and command payload structs used by `mxl5xx.c`. Important symbols are `BUILD_HYDRA_CMD`, `MBIN_*` headers, `MXL_HYDRA_*` command IDs/device types/SKU types, and payload structs like `MXL_HYDRA_DEMOD_PARAM_T`, `MXL_HYDRA_MPEGOUT_PARAM_T`, and `MXL_HYDRA_TUNER_CMD`. This file is the semantic contract between host driver and MaxLinear firmware/register interface. Risks/study points: many structs are not marked packed, endianness is handled manually rather than by typed accessors, and several enums/constants appear broader than what the current C file actually supports.
