# Research: sources/bpf-next/include/linux/mfd/mt6332/core.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6332/core.h`
- Purpose: MT6332 interrupt numbering and bank metadata for a four-control-register IRQ layout.
- Important symbols: `enum mt6332_irq_status_numbers` with bank jumps at 16, 32, 45, and 48; companion `MT6332_IRQ_CON{0..3}_BASE/BITS` macros define each bank span.
- Dependencies/integration: designed for IRQ core code to map hardware status/mask registers into a linear IRQ domain.
- Risks: sparse numbering inside banks means code must use the provided base/bit macros rather than assuming perfectly contiguous 16-bit windows.
- Study notes: the interrupt space mixes charger/flash faults, thermal/battery/FG events, speaker, BIF, and regulator overcurrent, showing the PMIC’s broad functional scope.
