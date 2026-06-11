# Research: sources/bpf-next/include/linux/resctrl.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/resctrl.h`
Purpose: main internal/public header for the resctrl subsystem, describing resources, domains, schemas, monitoring/control capabilities, pseudo-locking, MBM/CQM support, and architecture hook APIs. Important symbols include resource/domain iterators, enums like `resctrl_res_level`, `resctrl_conf_type`, `resctrl_scope`, structures such as `rdt_domain_hdr`, `rdt_ctrl_domain`, `rdt_l3_mon_domain`, `rdt_resource`, `resctrl_schema`, and a large set of arch hooks (`resctrl_arch_*`). Integration role is to bind generic resctrl core logic to architecture-specific hardware implementations, especially x86 RDT and Arm-style resource control backends. Risks are complexity and coupling: many APIs must be invoked on specific CPUs or contexts, some helpers assume exact schema semantics, and the header mixes user-visible policy concepts with arch-private monitoring details.
