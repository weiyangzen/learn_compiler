# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_fw.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_fw.c`
- Purpose: firmware discovery, compatibility checks, address-range validation, memory object setup, image loading, workaround derivation, and boot-parameter population.
- Important symbols: firmware file table `fw_names[]`, API compatibility helpers/macros, `ivpu_fw_parse()`, `ivpu_fw_mem_init()`, `ivpu_fw_load()`, `ivpu_fw_boot_params_setup()`, scheduler-mode selection, preemption-buffer parsing, and workaround init for `disable_d0i3_msg`.
- Dependencies/integration: depends on firmware header/boot ABI (`vpu_boot_api.h`), HW ranges and telemetry data, GEM BO creation, MMU RO mapping, IPC buffers, PM timestamps, and driver module params.
- Risks/study notes: this file is a major ABI gatekeeper. It rejects bad header versions, out-of-range load addresses, invalid entry points, oversize SHAVE NN firmware, and incompatible API majors. Warm boot updates only variable boot params; cold boot rebuilds the full structure.
