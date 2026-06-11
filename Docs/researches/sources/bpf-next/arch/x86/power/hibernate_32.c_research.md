# Research: sources/bpf-next/arch/x86/power/hibernate_32.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/power/hibernate_32.c`
Builds temporary 32-bit resume page tables from resume-safe pages, maps kernel text for the final jump, maps low memory physically, and then invokes `restore_image()`. Dependencies are 32-bit paging mode details, `get_safe_page()`, and `restore_jump_address/jump_address_phys`. Study note: it opportunistically uses large pages when `X86_FEATURE_PSE` is present.
