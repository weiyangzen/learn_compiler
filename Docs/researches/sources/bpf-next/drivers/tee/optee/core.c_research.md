# Research: sources/bpf-next/drivers/tee/optee/core.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/optee/core.c`
- Purpose: common OP-TEE provider initialization/teardown plus RPMB/bus-scanning helpers.
- Important symbols/config: `optee_core_init()` registers RPMB interface callbacks, then attempts both SMC and FFA ABI registrations; `optee_open()` initializes per-context data and enforces single supplicant context; `optee_remove_common()` tears down devices, notifications, arg cache, pools, and supplicant state; sysfs attribute `rpmb_routing_model` reports `"kernel"` vs `"user"`.
- Dependencies: TEE core, RPMB subsystem, workqueues, notifier chains, OP-TEE ABI-specific registration functions, and device enumeration support.
- Integration role: owns provider-global lifecycle and shared facilities around whichever transport ABI succeeds.
- Risks: OP-TEE is intentionally disabled in kdump kernels due to secure-world suspended-thread recovery issues; teardown ordering matters because devices must be unregistered before freeing shared resources.
- Study notes: this file is the top of the OP-TEE stack. The dual `smc_abi_rc` / `ffa_abi_rc` flow is central to how runtime binding works.
