# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_lpc.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_lpc.c`
LPC transport for ChromeOS/Framework ECs, with support for both classic ChromeOS EC I/O windows and Microchip MEC-style EMI access. Key areas are the `cros_ec_lpc` backend struct, the standard vs MEC read/write helpers, protocol v2/v3 transfer functions, `cros_ec_lpc_readmem()`, ACPI notify handling, quirk tables, and probe-time detection/reservation logic. It integrates with ACPI, DMI, MMIO/I/O port access, the MEC helper file, and the generic EC core. Risks/study notes: probe contains layered fallback heuristics and several platform quirks, so correctness depends heavily on detection order; ACPI notify handling doubles as panic and MKBP event plumbing.
