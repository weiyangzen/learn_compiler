# Research: sources/bpf-next/include/linux/firmware/cirrus/cs_dsp.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/cirrus/cs_dsp.h`
- Purpose: comprehensive Cirrus Logic DSP firmware/control API for ADSP1/ADSP2/Halo cores.
- Important symbols: region masks/constants, `struct cs_dsp`, `cs_dsp_coeff_ctl`, algorithm/region descriptors, client callback table `cs_dsp_client_ops`, lifecycle APIs (`*_init`, `*_power_up/down`, `run`, `stop`, `remove`), control read/write helpers, write-sequence helpers, and bitstream chunk utilities (`struct cs_dsp_chunk`).
- Dependencies/integration: built on regmap, firmware loader, debugfs, mutexes, and WMFW firmware metadata. It is the main contract between Cirrus codec/amp drivers and shared DSP support code.
- Risks/study notes: `pwr_lock` serializes most power/control transitions. The API is stateful (`booted`, `running`, `hibernating`) and firmware-format-aware (`fw_id`, `fw_vendor_id`, `wmfw_ver`). DSP word size is 24 bits (`CS_DSP_DATA_WORD_SIZE == 3`), which is an easy source of packing mistakes.
