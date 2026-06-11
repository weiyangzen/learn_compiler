# Research: sources/bpf-next/drivers/firmware/trusted_foundations.c

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/trusted_foundations.c`
- Purpose: ARM Trusted Foundations firmware shim. It registers `firmware_ops` so generic ARM power-management code can enter TF low-power modes and, when enabled, perform secure L2X0 cache maintenance.
- Important symbols: `tf_generic_smc()` is the raw SMC wrapper with inline ARM assembly; `tf_set_cpu_boot_addr()` stores the resume vector; `tf_prepare_idle()` maps generic TF PM modes to firmware SMC arguments; `tf_cache_write_sec()` overrides `outer_cache.write_sec` under `CONFIG_CACHE_L2X0`.
- Dependencies/integration: depends on ARM firmware infrastructure (`register_firmware_ops`), optional L2X0 outer-cache support, and DT discovery of `"tlm,trusted-foundations"` via `of_register_trusted_foundations()`.
- Risks/study notes: global state (`tf_idle_mode`, `cpu_boot_addr`) is shared and unsynchronized. DT registration panics if TF version properties are missing. The secure cache hook only handles `L2X0_CTRL`, so the integration surface is intentionally narrow and ARM/L2X0-specific.
