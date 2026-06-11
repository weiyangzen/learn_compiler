# Research: sources/bpf-next/drivers/firmware/tegra/bpmp.c

Source group: `group-001299-53f6e41f693c`
Grouped report: `Docs/researches/groups/group-001299-53f6e41f693c_research.md`

## `sources/bpf-next/drivers/firmware/tegra/bpmp.c`
- Purpose: generic Tegra BPMP IPC core: phandle lookup, request/response transport, threaded and atomic MRQ submission, inbound MRQ dispatch, firmware probing, and optional clock/reset/power/debugfs child initialization.
- Important symbols: `tegra_bpmp_transfer_atomic()` uses the dedicated CPU TX channel under IRQ-disabled context; `tegra_bpmp_transfer()` allocates a threaded channel slot, writes the request, rings the doorbell, waits on completion, then reads and releases the slot; MRQ helpers include `tegra_bpmp_request_mrq()`, `tegra_bpmp_mrq_return()`, `tegra_bpmp_mrq_is_supported()`, and built-in ping/tag discovery during probe.
- Dependencies/integration: fully backend-driven through `struct tegra_bpmp_ops`; children are discovered via `nvidia,bpmp` phandles and local DT subnodes; feature init branches on `#clock-cells`, `#reset-cells`, and `#power-domain-cells`.
- Risks/study notes: on threaded transfer failure after slot allocation (`ring_doorbell` error or completion timeout), the code returns without clearing `threaded.allocated`/`threaded.busy` or releasing the semaphore, so channel capacity can leak permanently; inbound MRQ handlers execute while `bpmp->lock` is held, so handler design must avoid lock-recursive or sleeping behavior.
