# Research: sources/bpf-next/drivers/nvme/host/fault_inject.c

Source group: `group-002932-010bf508973f`
Grouped report: `Docs/researches/groups/group-002932-010bf508973f_research.md`

## `sources/bpf-next/drivers/nvme/host/fault_inject.c`
- Purpose: debugfs-driven fault injection for NVMe requests, both per-controller and per-namespace, used to simulate NVMe completion status failures and optional DNR behavior.
- Important symbols/configuration: boot/module parameter `fail_request` seeds a global `fail_default_attr`. `nvme_fault_inject_init` creates a debugfs directory named after the device, a `fault_inject` attribute set, plus writable `status` and `dont_retry` controls. Default injected status is `NVME_SC_INVALID_OPCODE` with `dont_retry = true`.
- Request path integration: `nvme_should_fail` inspects the request’s `gendisk` to choose namespace-level or controller-level fault injector state, calls generic `should_fail`, and if triggered writes an NVMe status directly into `nvme_req(req)->status`, optionally OR-ing `NVME_STATUS_DNR`.
- Dependencies: kernel fault-injection framework, debugfs, request queue/disk plumbing, and NVMe request accessors from `nvme.h`.
- Risks: this mutates request completion state in-place and is intended for test/debug only. Missing or unexpected `disk->private_data` emits `WARN_ONCE`. Because it injects protocol-visible status codes, higher layers exercise the same retry/failover logic as real hardware errors.
- Study notes: useful alongside `core.c` request completion code, because injected `status` values flow into `nvme_decide_disposition`, retry limits, logging, and block status translation.
