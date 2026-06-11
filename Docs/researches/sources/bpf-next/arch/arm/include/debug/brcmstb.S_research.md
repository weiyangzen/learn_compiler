# Research: sources/bpf-next/arch/arm/include/debug/brcmstb.S

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/debug/brcmstb.S`
Purpose: sophisticated early-debug UART selector for many Broadcom STB families. Key symbols/config: family-specific physical UART bases, runtime chip detection from top-control product ID and CPU type, stateful `brcmstb_uart_config` storage, endian-aware 8250-style send/busy macros. Dependencies/integration: shared between decompressor and kernel early debug; assumes writeable storage and uses CP15/physical MMIO before full MMU setup. Risks/study notes: this is one of the more complex debug headers because it caches probe results across inclusions and handles multiple memory maps (including B53/V7 variants).
