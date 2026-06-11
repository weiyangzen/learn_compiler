# Research: sources/bpf-next/arch/powerpc/tools/unrel_branch_check.sh

Source group: `group-000854-95799ba161a3`
Grouped report: `Docs/researches/groups/group-000854-95799ba161a3_research.md`

## `sources/bpf-next/arch/powerpc/tools/unrel_branch_check.sh`
- Purpose: scans early unrelocated kernel code for suspicious relative branches that target relocated code outside the interrupt/head region.
- Important symbols/config: uses `__end_interrupts` as stop address and explicitly exempts `__start_initialization_multiplatform`. Parses objdump disassembly and normalizes GNU/Clang branch syntax differences.
- Dependencies: supplied `objdump`, `nm`, `vmlinux`, shell arithmetic, `sed`.
- Integration role: another build-time guard for fragile early-boot code layout, complementary to `head_check.sh`.
- Risks: output parsing is complex and format-sensitive. The branch decoding logic handles multiple syntaxes manually and could misclassify future objdump changes.
- Study notes: this script doubles as documentation of which early branches are intentionally allowed and which are considered dangerous.
