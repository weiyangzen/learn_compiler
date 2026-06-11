# Research: sources/bpf-next/drivers/vdpa/pds/cmds.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/pds/cmds.c`
Purpose: firmware/adminq command wrappers for Pensando vDPA devices.

Important symbols/configuration: `pds_vdpa_init_hw()`, `pds_vdpa_cmd_reset()`, `pds_vdpa_cmd_set_status()`, `pds_vdpa_cmd_set_mac()`, `pds_vdpa_cmd_set_max_vq_pairs()`, `pds_vdpa_cmd_init_vq()`, and `pds_vdpa_cmd_reset_vq()` each populate a `union pds_core_adminq_cmd` and submit it through `pds_client_adminq_cmd()`.

Dependencies/integration: depends on PDS adminq ABI structs/opcodes from `<linux/pds/...>` and on `struct pds_vdpa_device` queue state from `vdpa_dev.h`. `vdpa_dev.c` uses these wrappers when transitioning status and queue readiness.

Risks: queue length is passed as `ilog2(vq_info->q_len)`, so queue sizes must be valid powers of two; packed-ring state is represented by XOR-ing indexes with `invert_idx`; errors are mostly logged at `dev_dbg`, so failures can be quiet in normal logs.

Study notes: this file is the ABI boundary to device firmware. The `reset_vq` completion returns queue indices, making it the source of truth for migration/state save after firmware-side reset.
