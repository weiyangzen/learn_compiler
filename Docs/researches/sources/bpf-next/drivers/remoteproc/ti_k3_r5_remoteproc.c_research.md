# Research: sources/bpf-next/drivers/remoteproc/ti_k3_r5_remoteproc.c

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/remoteproc/ti_k3_r5_remoteproc.c`
- Purpose: TI K3 R5F cluster remoteproc driver. It models cluster-wide execution modes (`SPLIT`, `LOCKSTEP`, `SINGLECPU`, `SINGLECORE`), manages reset/power sequencing through TI-SCI, and exposes one or two `struct rproc` instances depending on mode.
- Important symbols: `struct k3_r5_soc_data`, `struct k3_r5_cluster`, `struct k3_r5_core`; mode-sensitive helpers like `k3_r5_split_release/reset()`, `k3_r5_lockstep_release/reset()`, `k3_r5_rproc_prepare/unprepare/start/stop()`, `k3_r5_rproc_configure()`, and `k3_r5_rproc_configure_mode()`. `k3_r5_rproc_da_to_va()` extends address translation to SRAM plus common TCM/DDR handling.
- Dependencies/config: heavy use of TI-SCI (`ti_sci_proc_*`, `dev_ops.get_device/put_device`), common K3 remoteproc helpers (`k3_rproc_*`, reserved memory, mailbox), reset controller API, and DT properties such as `ti,cluster-mode`, `ti,sci-dev-id`, `ti,sci-proc-ids`, `ti,atcm-enable`, `ti,btcm-enable`, `ti,loczrama`, `sram`. SoC match data drives TCM sizing/autoinit and mode support.
- Integration role: `probe()` populates child core devices, builds a cluster list, initializes each core’s TCM/SRAM mappings, requests TI-SCI processor control, detects IPC-only vs remoteproc mode, configures cluster/core boot flags, and registers remoteproc devices. Lockstep/single-CPU/single-core modes intentionally expose only one rproc.
- Risks/study notes: sequencing is subtle and stateful. Core0/core1 ordering is enforced with wait queues and 2s timeouts; failures can surface as `-EPERM`. IPC-only mode mutates `rproc->ops` at runtime and trusts firmware-reported state. TCM device-address placement still has a TODO and assumes only two placements (`0` and `0x41010000`). Error unwind paths in split mode are nontrivial and worth tracing carefully when studying attach/detach failures.
