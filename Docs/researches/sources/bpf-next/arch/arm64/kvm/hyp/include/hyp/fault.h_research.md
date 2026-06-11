# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/fault.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/hyp/fault.h`
- Purpose: helpers to determine fault translatability and populate KVM fault info from FAR/HPFAR/PAR.
- Important symbols/config:
  `__fault_safe_to_translate()`, `__translate_far_to_hpfar()`, `__hpfar_valid()`, `__get_fault_info()`.
- Dependencies/integration:
  used by hyp trap fixup to capture guest abort metadata; may perform EL1-stage AT translation as fallback.
- Risks:
  translation fallback must preserve/restore `PAR_EL1`; SEA/security/ext-abort cases are explicitly excluded from synthetic translation.
  affected by erratum `ARM64_WORKAROUND_834220`.
- Study notes:
  HPFAR validity rules are architecture-specific and condensed here; this header centralizes that policy.
