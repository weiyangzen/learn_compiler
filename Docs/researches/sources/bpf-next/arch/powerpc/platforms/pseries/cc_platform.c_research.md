# Research: sources/bpf-next/arch/powerpc/platforms/pseries/cc_platform.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/cc_platform.c`
- Purpose: pSeries implementation of generic confidential-computing attribute query.
- Important symbols/config: `cc_platform_has()` currently recognizes only `CC_ATTR_MEM_ENCRYPT` and proxies it to `is_secure_guest()`.
- Dependencies/integration: exported through `EXPORT_SYMBOL_GPL`, allowing generic CC code to ask platform capability questions; built only when `CONFIG_ARCH_HAS_CC_PLATFORM` is enabled via the Makefile/Kconfig path.
- Risks/study notes: intentionally narrow surface; all non-memory-encryption attributes return false.
