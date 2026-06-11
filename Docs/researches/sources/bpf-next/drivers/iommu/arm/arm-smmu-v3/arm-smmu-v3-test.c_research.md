# Research: sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-test.c

Source group: `group-002046-9f57ef50df33`
Grouped report: `Docs/researches/groups/group-002046-9f57ef50df33_research.md`

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-test.c`
Purpose: KUnit tests for arm-smmu-v3 entry-writing correctness, especially hitless STE/CD transitions and invalidation-set bookkeeping.

Important symbols/configuration:
- Test harness types: `struct arm_smmu_test_writer`, `test_ste_ops`, `test_cd_ops`.
- Transition validators: `arm_smmu_v3_test_ste_expect_transition()`, `arm_smmu_v3_test_cd_expect_transition()`.
- Synthetic entry builders: `arm_smmu_test_make_cdtable_ste()`, `arm_smmu_test_make_s2_ste()`, `arm_smmu_test_make_s1_cd()`, `arm_smmu_test_make_sva_cd()`.
- Coverage includes bypass/abort/CD-table/S2/nested transitions, stall-enabled variants, SVA release CDs, and invalidation merge/unref/purge logic (`arm_smmu_v3_invs_test()`).
- Suite registration: `kunit_test_suites(&arm_smmu_v3_test_module)`.

Dependencies:
- KUnit, arm-smmu-v3 exported helper functions, fake minimal `arm_smmu_device`/`mm_struct` scaffolding.

Integration role:
- Encodes nontrivial behavioral expectations for hitless entry updates and invalidation reference accounting; this is a strong guide to intended semantics in the production arm-smmu-v3 code.

Risks:
- Tests are tightly coupled to entry layout and update sequencing; production changes to STE/CD safe-update rules will need synchronized test updates.
- Uses synthetic feature/device state, so it validates logic invariants, not full hardware interaction.

Study notes:
- High-value reading for understanding what “hitless” means in this codebase: entries must stay equivalent to either old or new configuration in all currently used bits throughout the transition.
