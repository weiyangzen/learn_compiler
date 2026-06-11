# Research: sources/bpf-next/drivers/fpga/altera-freeze-bridge.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/altera-freeze-bridge.c`
- Purpose: bridge driver for Altera freeze bridge hardware, used to quiesce traffic around partial reconfiguration.
- Important symbols: CSR offsets/status bits for freeze/unfreeze handshakes; `altera_freeze_br_do_freeze()` and `_do_unfreeze()` drive the state machine; `enable_set` chooses timeout from `fpga_image_info`.
- Dependencies/config: uses a memory-mapped CSR resource and checks revision against `FREEZE_CSR_SUPPORTED_VERSION` or `FREEZE_CSR_OFFICIAL_VERSION`.
- Integration role: registers an `fpga_bridge` named `freeze`; bridge state is cached in `priv->enable` and tied to the bridge framework.
- Risks/study notes: illegal-request handling is built into the polling loop; repeated enable/disable relies on hardware status bits remaining coherent, and failure paths may leave control bits transiently asserted until the cleanup write.
