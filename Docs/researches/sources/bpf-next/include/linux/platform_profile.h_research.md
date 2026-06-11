# Research: sources/bpf-next/include/linux/platform_profile.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_profile.h`
Purpose: generic sysfs-facing platform performance-profile API. Key symbols: `enum platform_profile_option`, `struct platform_profile_ops`, registration/removal helpers, and notification/cycle functions. Integration role is exposing platform thermal/performance mode choices in a common class device. Risks/study: `probe` and `hidden_choices` shape which profiles are visible/settable; driver callbacks must keep firmware state and sysfs in sync.
