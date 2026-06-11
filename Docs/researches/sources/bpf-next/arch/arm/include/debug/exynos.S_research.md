# Research: sources/bpf-next/arch/arm/include/debug/exynos.S

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/debug/exynos.S`
Purpose: early debug UART selection for Samsung Exynos 4/5 families. Key symbols/config: chooses UART base by CPU ID/registers, keeps 1MB-aligned virtual mapping, applies `CONFIG_DEBUG_S3C_UART` offset, and then includes shared Samsung UART helpers. Dependencies/integration: uses CP15 ID registers plus `debug/samsung.S` behavior. Risks/study notes: boot CPU detection determines UART family, so wrong ID assumptions would break very-early output.
