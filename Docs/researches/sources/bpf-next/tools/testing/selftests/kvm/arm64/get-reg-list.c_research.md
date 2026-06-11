# Research: sources/bpf-next/tools/testing/selftests/kvm/arm64/get-reg-list.c

Source group: `group-004622-b4d37d1c2e74`
Grouped report: `Docs/researches/groups/group-004622-b4d37d1c2e74_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/arm64/get-reg-list.c`
- Purpose: regression test support for `KVM_GET_REG_LIST` on arm64, with blessed register sets for multiple vCPU feature combinations.
- Important symbols/config: `feat_id_regs[]` feature gating table, `filter_reg()`, `check_supported_feat_reg()`, `check_reject_set()`, `finalize_vcpu()`, `print_reg()`, large register arrays (`base_regs`, `pmu_regs`, `vregs`, `sve_regs`, `pauth_*`, `el2_regs`), and `vcpu_configs[]`.
- Dependencies/integration: depends on KVM register-ID encodings, feature bits in ID registers, and helper structs like `vcpu_reg_list`/`vcpu_reg_sublist` defined elsewhere.
- Integration role: encodes the expected ABI surface for multiple finalized/non-finalized vCPU configurations: PMU, SVE, pointer auth, EL2, EL2_E2H0.
- Risks: the blessed lists are hand-maintained and highly sensitive to kernel ABI drift; comments call out known oddities such as swapped definitions for timer register IDs.
- Study notes: `print_reg()` and `*_id_to_str()` are introspection/debug aids for regenerating or auditing blessed lists; the sublist macros are the quickest way to see feature composition.
