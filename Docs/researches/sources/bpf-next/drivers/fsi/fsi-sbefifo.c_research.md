# Research: sources/bpf-next/drivers/fsi/fsi-sbefifo.c

Source group: `group-001303-67543f173c6a`
Grouped report: `Docs/researches/groups/group-001303-67543f173c6a_research.md`

## `sources/bpf-next/drivers/fsi/fsi-sbefifo.c`
- Purpose: driver for the POWER Self Boot Engine FIFO device, providing both exported in-kernel command submission and a userspace char-device interface with timeout/reset controls.
- Important symbols: FIFO register map and status bits; `struct sbefifo` core state with `broken`, `dead`, `async_ffdc`, and timeout tuning; exported APIs `sbefifo_submit()` and `sbefifo_parse_status()`. Internal command flow is cleanup/reset -> send command words -> read response until EOT -> parse status/FFDC.
- Dependencies/integration: FSI core device accessors, OF child creation for downstream platform devices like OCC, char-device plumbing via `fsi_get_new_minor()`, and uapi ioctl commands from `<uapi/linux/fsi.h>`.
- Risks: robust but intricate state machine. Error paths can mark the FIFO broken and attempt resets; async FFDC collection adds another command path before normal requests. Userspace write queues a pending command and actual execution happens on read, which is easy to misuse if the interface contract is forgotten.
- Study notes: this is the command-transport substrate for `fsi-occ.c`. `sbefifo_parse_status()` is the key decoder for SBE responses and FFDC trailers.
