# Research: sources/bpf-next/drivers/input/keyboard/lpc32xx-keys.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/lpc32xx-keys.c`
- Purpose: matrix keypad driver for the LPC32xx key scan interface.
- Important symbols/config: device-tree parsing requires square matrix and custom properties `nxp,debounce-delay-ms` and `nxp,scan-delay-ms`; IRQ path `lpc32xx_kscan_irq()` reads per-column state registers and diffs against `lastkeystates`.
- Dependencies/integration: platform MMIO + clock + IRQ, Linux matrix keypad helpers, open/close hooks to gate clock usage, simple suspend/resume with input mutex.
- Risks/study notes: hardware only supports square matrices here because DT parser rejects `rows != columns`; initial register programming happens during probe with clock temporarily enabled, but key state buffer starts zeroed, so first IRQ determines baseline.
