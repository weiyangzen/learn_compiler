# Research: sources/bpf-next/arch/mips/mm/physaddr.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mm/physaddr.c`
- Purpose: checked wrappers around virtual-to-physical and symbol-to-physical translation.
- Important symbols/config: `__debug_virt_addr_valid()` permits `MAX_DMA_ADDRESS` specially and otherwise validates only linear kernel addresses, with `CONFIG_EVA`/`CONFIG_HIGHMEM` affecting the rule. `__virt_to_phys()` warns on misuse and delegates to `__virt_to_phys_nodebug()`. `__phys_addr_symbol()` bounds-checks against `_text`..`_end`.
- Dependencies/integration: used by generic kernel address translation paths; exports both helpers.
- Risks/study notes: these are debug-oriented guardrails, not strong safety barriers. The special-case allowance for `MAX_DMA_ADDRESS` is intentional compatibility debt.
