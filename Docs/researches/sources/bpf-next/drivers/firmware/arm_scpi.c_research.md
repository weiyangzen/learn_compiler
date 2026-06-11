# Research: sources/bpf-next/drivers/firmware/arm_scpi.c

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/arm_scpi.c`
- Purpose: ARM SCPI transport/command driver over mailbox/shared memory, exposing clocks, DVFS, sensors, and device power-state services to the kernel through `struct scpi_ops`.
- Important symbols: `struct scpi_xfer`, `struct scpi_chan`, `struct scpi_drvinfo`, `scpi_send_message()`, `scpi_process_cmd()`, `scpi_probe()`, plus dual command maps (`scpi_std_commands` vs `scpi_legacy_commands`) and packed shared-memory layouts for standard vs legacy firmware.
- Dependencies/integration: depends on mailbox, DT `mboxes`/`shmem`, PM OPP, and `linux/scpi_protocol.h`; registers as `arm,scpi` / `arm,scpi-pre-1.0`, exports `get_scpi_ops()`, publishes sysfs version attributes, and populates child OF devices.
- Risks/study notes: singleton global `scpi_info` means one active SCPI instance and global mutation of `scpi_ops` for legacy mode; legacy RX matching is FIFO/head-based because replies lack command IDs; fixed `MAX_SCPI_XFERS` and 30 ms timeout can throttle or drop under load; little-endian conversion is mandatory across all SCP-shared buffers.
