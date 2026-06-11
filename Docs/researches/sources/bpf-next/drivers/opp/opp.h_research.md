# Research: sources/bpf-next/drivers/opp/opp.h

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/opp/opp.h`
- Purpose: internal header for the OPP core, defining the private table/OPP/device structures and internal helper prototypes used across `drivers/opp`.
- Important symbols/config: `struct dev_pm_opp` stores availability, rates, supplies, bandwidth, DT node, required OPP links; `struct opp_table` stores shared table state, device list, clock/regulator/interconnect resources, required device/table links, supported-hardware filters, DT property postfix name, and debugfs state. Config flags such as `OPP_CONFIG_CLK`, `OPP_CONFIG_REGULATOR`, `OPP_CONFIG_SUPPORTED_HW`, `OPP_CONFIG_REQUIRED_DEV` describe caller-provided setup.
- Dependencies: includes public `linux/pm_opp.h` plus notifier, interconnect, kref, list, and device primitives. Conditional OF and DEBUG_FS blocks expose stubbed no-op helpers when features are disabled.
- Integration role: this header is the contract between the generic OPP core and OF/debug/resource backends. `of.c` and platform-specific helpers depend on its structure layout and helper prototypes.
- Risks: many invariants are implicit rather than type-enforced, especially `regulator_count` (`-1/0/>0` tri-state), `shared_opp`, and `lazy` list membership. Consumers must honor locking comments and kref ownership rules.
- Study notes: treat `opp_table` as the central runtime object. `opp_tables` plus `opp_table_lock` define global discovery/sharing semantics; per-table `lock` protects `opp_list` and `dev_list`.
