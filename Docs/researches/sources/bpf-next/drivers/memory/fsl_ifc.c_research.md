# Research: sources/bpf-next/drivers/memory/fsl_ifc.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/fsl_ifc.c`
- Purpose: Freescale Integrated Flash Controller parent driver; initializes controller-wide state, exposes helper exports, handles controller/NAND IRQs, and populates child devices.
- Important symbols/config: global exported singleton `fsl_ifc_ctrl_dev`; helper exports `convert_ifc_address()` and `fsl_ifc_find()`; IRQ paths `fsl_ifc_ctrl_irq()` and `fsl_ifc_nand_irq()`; controller init in `fsl_ifc_ctrl_init()`.
- Dependencies/integration: OF-based platform driver; child devices are created with `of_platform_default_populate()`, so NAND/NOR clients depend on this parent probing first.
- Risks/study notes: global singleton design tightly couples all IFC consumers to one controller instance; older non-devm patterns (`of_iomap`, manual `request_irq/free_irq`) increase cleanup complexity; controller IRQ also wakes NAND waiters because NAND events are split across two interrupt sources.
