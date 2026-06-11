# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_with_mmcr2_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/cycles_with_mmcr2_test.c`
Checks that user-accessible `MMCR2` bits survive EBB activity: alternates between two expected values, runs busy loops until enough EBBs occur, and flags any unexpected readback. Dependencies are PMC1 cycle counting and direct SPR access; the main risk is limited coverage to two handcrafted `MMCR2` patterns.
