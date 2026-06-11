# Research: sources/bpf-next/drivers/mmc/core/pwrseq.h

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/pwrseq.h`
- Purpose: public interface for MMC power-sequence providers and host-side consumers.
- Important symbols/configuration: `struct mmc_pwrseq_ops` defines `pre_power_on`, `post_power_on`, `power_off`, `reset`; `struct mmc_pwrseq` carries ops, owning device, list linkage, and module owner; `CONFIG_OF` gates real APIs versus stubs.
- Dependencies: included by the registry and provider implementations.
- Integration role: ABI-like header for pluggable power-sequence modules.
- Risks: non-OF builds silently reduce most functions to no-ops or `-ENOSYS`, so callers must tolerate absent sequencing.
- Study notes: useful to read before any provider file; it defines the only supported hooks.
