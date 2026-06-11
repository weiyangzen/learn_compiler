# Research: sources/bpf-next/drivers/cpufreq/brcmstb-avs-cpufreq.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/brcmstb-avs-cpufreq.c`
Purpose: cpufreq driver for Broadcom STB systems where a separate AVS firmware/co-processor performs DFS/DVFS and exposes a mailbox command interface.

- Important symbols:
  - Extensive mailbox register and command/status definitions.
  - `struct private_data` stores mailbox mappings, completion/semaphore synchronization, cached PMAP, and optional IRQ.
  - `__issue_avs_command()` is the core transport routine: serialize access, write args, trigger firmware, wait by IRQ or polling, decode status, and return output args.
- Core flow:
  - `brcm_avs_prepare_init()` maps firmware regions, installs IRQ if available, and validates firmware via magic + `GET_PMAP`.
  - `brcm_avs_get_freq_table()` iterates P-states `P0..P4`, sets each, reads actual frequency, and builds the cpufreq table.
  - `brcm_avs_cpufreq_init()` shares one policy across all CPUs, enables AVS mode, and seeds `policy->cur`.
- Dependencies: DT-compatible memory regions, mailbox MMIO, interrupts/completions, cpufreq core.
- Integration role: firmware-fronted cpufreq driver exposing extra read-only attrs (`brcm_avs_pstate`, `mode`, `pmap`, `voltage`, `frequency`) for observability.
- Risks:
  - Transport is synchronous and timeout-driven; firmware stalls surface as `-ETIMEDOUT`.
  - `brcm_avs_get_freq_table()` perturbs live P-state during probing.
  - Shared clock/voltage across CPUs is hard-coded via `cpumask_setall(policy->cpus)`.
- Study notes: the transport/firmware protocol is the real substance here; cpufreq integration is comparatively thin.
