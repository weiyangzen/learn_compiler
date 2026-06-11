# Research: sources/bpf-next/drivers/edac/skx_base.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/skx_base.c`
- Purpose: Skylake Xeon EDAC front-end. It discovers socket/IMC/channel PCI functions, registers `mem_ctl_info` instances, installs MCE decode callbacks, and performs address decode for native DDR4/NVDIMM error reporting.
- Important symbols/config: `skx_cfg` describes the Skylake resource layout; `skx_all_munits[]` is the PCI device manifest; `get_all_munits()` binds discovered devices into `struct skx_dev`; decode pipeline is `skx_sad_decode()` -> `skx_tad_decode()` -> `skx_rir_decode()` -> `skx_mad_decode()`. `skx_init()` gates on `ghes_get_devices()`, existing EDAC owner, hypervisor presence, and `x86_match_cpu(skx_cpuids)`.
- Dependencies/integration: relies heavily on helpers exported by `skx_common.c`/`.h` (`skx_get_hi_lo`, `skx_get_all_bus_mappings`, `skx_register_mci`, `skx_set_decode`, `skx_remove`, `skx_adxl_get`). Integrates with PCI config space, x86 MCE notifier chain, EDAC core, and optional ADXL firmware decoding for NVDIMM/2LM cases.
- Risks: decode logic is register-layout-specific and sensitive to interleave/mod3 rules; `SAD` “remote” restart handling only tolerates one remote hop; DIMM ECC enable check rejects populated IMCs without ECC; NVDIMM presence changes decode selection and can disable native decode if ADXL succeeds.
- Study notes: focus on the sequence of address transformations and the meaning of `mcroute`; `skx_show_retry_rd_err_log()` is useful for understanding supplemental retry/corrected-error telemetry.
