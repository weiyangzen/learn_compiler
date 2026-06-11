# Research: sources/bpf-next/drivers/comedi/drivers/ni_labpc.c

Source group: `group-001206-9454b852226c`
Grouped report: `Docs/researches/groups/group-001206-9454b852226c_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_labpc.c`
Purpose: ISA front-end for NI Lab-PC series boards, with shared functional logic delegated to `ni_labpc_common.c` and optional ISA DMA delegated to `ni_labpc_isadma.c`. This file mainly defines the ISA board table and attach policy.

Important symbols/configuration: `labpc_boards[]` encodes AI speed, AO presence, and whether the board is a Lab-PC-1200 variant with extra registers. `labpc_attach()` requests the I/O region, calls `labpc_common_attach(dev, irq, 0)`, and conditionally initializes DMA if an IRQ was obtained. `labpc_detach()` pairs this by freeing DMA, then calling common detach and legacy detach.

Dependencies/integration: This is glue over the shared Lab-PC core. It depends on the helper header/API in `ni_labpc.h` and DMA hooks from `ni_labpc_isadma.h`.

Risks/study notes: Behavior differences between Lab-PC+ and Lab-PC-1200 are mostly encoded in the shared code, not here. DMA initialization is gated on `dev->irq`, so DMA-only operation is intentionally unsupported.
