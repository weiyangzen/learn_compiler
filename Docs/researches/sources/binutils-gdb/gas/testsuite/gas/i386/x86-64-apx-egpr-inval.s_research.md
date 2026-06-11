# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-egpr-inval.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-egpr-inval.s`
Very broad negative corpus showing where APX EGPRs must not be accepted: feature-disabled base instructions, legacy SSE/AVX/VEX forms, XSAVE-family mem operands, and `{vex}` uses; role is cross-feature gating for r16-r31; risk is accidental promotion admitting EGPRs into unsupported templates.
