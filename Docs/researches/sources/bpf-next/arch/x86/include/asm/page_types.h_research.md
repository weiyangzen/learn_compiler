# Research: sources/bpf-next/arch/x86/include/asm/page_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/page_types.h`
Unifies generic page constants across x86, including `PHYSICAL_*_MASK`, huge-page sizing, `PAGE_OFFSET`, `LOAD_PHYSICAL_ADDR`, and `__START_KERNEL`. It conditionally includes 32-bit or 64-bit page type headers and exposes runtime helpers like `pfn_range_is_mapped()`. Integration role: common bridge between architecture-specific page geometry and the rest of MM. Risk: `CONFIG_DYNAMIC_PHYSICAL_MASK` turns `__PHYSICAL_MASK` into runtime state, so constant-folding assumptions are invalid in some builds.
