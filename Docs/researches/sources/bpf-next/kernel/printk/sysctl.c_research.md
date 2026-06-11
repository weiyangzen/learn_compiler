# Research: sources/bpf-next/kernel/printk/sysctl.c

Source group: `group-003926-35e77ca86871`
Grouped report: `Docs/researches/groups/group-003926-35e77ca86871_research.md`

## `sources/bpf-next/kernel/printk/sysctl.c`
Purpose: registers `/proc/sys/kernel/*` sysctls related to printk behavior and access control.

Important symbols/configuration: `printk_sysctls[]` entries for `printk`, `printk_ratelimit`, `printk_ratelimit_burst`, `printk_delay`, `printk_devkmsg`, `dmesg_restrict`, and `kptr_restrict`. `proc_dointvec_minmax_sysadmin()` adds a `CAP_SYS_ADMIN` gate for sensitive toggles.

Dependencies: global printk tunables from elsewhere (`console_loglevel`, `printk_ratelimit_state`, `printk_delay_msec`, `devkmsg_log_str`, `dmesg_restrict`, `kptr_restrict`) plus generic sysctl handlers.

Integration role: bridges kernel printk globals into runtime sysctl configuration. `printk_sysctl_init()` installs the table under `kernel/`.

Risks: policy is split between generic sysctl bounds (`extra1/extra2`) and capability checks; changes here directly affect runtime observability and information exposure. `printk_devkmsg` delegates parsing to `devkmsg_sysctl_set_loglvl()`, so semantics depend on that external handler.

Study notes: this is mostly declarative. The main code-level behavior is the extra privilege gate for `dmesg_restrict` and `kptr_restrict`, not for the other printk knobs.
