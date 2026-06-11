# Research: sources/bpf-next/arch/powerpc/perf/power9-pmu.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/perf/power9-pmu.c`
Purpose: POWER9 PMU driver using ISA 2.07 common code plus POWER9-specific format exposure, event blacklists by chip revision, and extended register capability.
Key symbols/config: POWER9 raw encoding documentation, event enum inclusion, blacklist arrays `p9_dd21_bl_ev`/`p9_dd22_bl_ev`, `power9_check_attr_config()`, BHRB helpers, detailed `PMU_FORMAT_ATTR` breakdown for `config:0-51`, `power9_pmu`.
Dependencies/integration: depends on `isa207-common.h`, exports generic/cache/memory events, sets `PERF_REG_EXTENDED_MASK`, and uses PVR config/minor revision to choose blacklists before `register_power_pmu()`.
Risks/study notes: revision gating is central; unsupported sample-mode nibble `0xC` is rejected, cache PMC4 group constraints are enforced through `group_constraint_mask/val`, and blacklist omissions would create silent bad-event exposure on affected silicon.
