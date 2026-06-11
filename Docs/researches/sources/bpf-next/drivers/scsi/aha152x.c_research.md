# Research: sources/bpf-next/drivers/scsi/aha152x.c

Source group: `group-003172-b3b13674a588`
Grouped report: `Docs/researches/groups/group-003172-b3b13674a588_research.md`

## `sources/bpf-next/drivers/scsi/aha152x.c`
Purpose: full Linux SCSI host driver for AHA-152x/AIC-6260 ISA-class adapters, including probe/autoconfig, queueing, bus-phase state machine, interrupt handling, error recovery, and procfs diagnostics.

Important symbols/configuration: `struct aha152x_hostdata` holds live bus/queue/state; `struct aha152x_cmd_priv` is per-command private state via `cmd_size`; `states[]` drives the phase engine (`seldo/msgi/datai/...`); module params and `struct aha152x_setup` control I/O, IRQ, SCSI ID, reconnect, parity, sync, delay, and geometry translation.

Dependencies: Linux SCSI midlayer (`scsi_host_template`, EH hooks, SG helpers, SPI transport helpers), ISA/PNP resource APIs, raw port I/O macros from `aha152x.h`, and workqueue/locking primitives.

Integration role: registers one or two legacy hosts, verifies IRQ by a software interrupt, then bridges low-level chip phases to midlayer completions via `queuecommand`, `scsi_done`, `bios_param`, and reset handlers; also supports PCMCIA/ISAPnP build variants through preprocessor paths.

Risks: the driver is heavily timing- and register-order-dependent, uses busy waits and direct FIFO draining/filling, and contains fail-hard paths (`aha152x_error()` panics). A notably suspicious visible bug is `if (syncneg)` in `msgi_run()` inside SDTR handling: `syncneg` is an enum constant, so that branch is always true. Debug/proc paths also assume internal scratch state is valid.

Study notes: start with `aha152x_probe_one()`, `aha152x_internal_queue()`, `intr()`, `is_complete()`, then the per-phase handlers (`busfree_run`, `seldo_run`, `msgi_run`, `datai_run`, `datao_run`). The command lifecycle is queue list -> `CURRENT_SC` -> `DONE_SC`/disconnect list -> completion or sense retry.
