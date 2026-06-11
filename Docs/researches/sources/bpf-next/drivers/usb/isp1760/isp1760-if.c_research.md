# Research: sources/bpf-next/drivers/usb/isp1760/isp1760-if.c

Source group: `group-003442-040caffcd925`
Grouped report: `Docs/researches/groups/group-003442-040caffcd925_research.md`

## `sources/bpf-next/drivers/usb/isp1760/isp1760-if.c`
Purpose: bus glue for ISP1760, supporting platform/OF probing and optional PCI probing for ISP1761-on-PLX designs.

Important symbols/configuration:
- PCI path:
  - `isp1761_pci_init()` validates scratch access via PLX windows and enables PLX interrupt forwarding.
  - `isp1761_pci_probe()` enables the PCI device and calls `isp1760_register()` on BAR/resource 3.
- Platform path:
  - `isp1760_plat_probe()` reads memory/IRQ resources and derives `devflags` from device tree properties.
  - DT properties interpreted here: compatible strings (`isp1760/1761/1763`), `bus-width`, `dr_mode`, `analog-oc`, `dack-polarity`, `dreq-polarity`.
- Module init registers platform driver and, when enabled, PCI driver; it also initializes shared HCD slab caches.

Dependencies/integration:
- Bridges bus resources to `isp1760_register()` / `isp1760_unregister()`.
- Tied to OF, platform, PCI, IRQ, and USB role helpers.

Risks:
- Platform probing hard-fails if there is no OF node; no non-DT platform-data path is kept.
- PCI support uses older direct `request_mem_region()` / `ioremap()` scratch testing flow and hard-coded BAR indices.

Study notes:
- This file defines how board wiring becomes `devflags`; that is the input contract for `isp1760-core.c`.
