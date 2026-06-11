# Research: sources/bpf-next/drivers/acpi/riscv/irq.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/riscv/irq.c`
- Purpose: manages RISC-V ACPI interrupt-controller discovery, GSI-to-controller mapping, probe ordering, and automatic dependency generation.
- Important symbols: global `ext_intc_list`; `arch_sort_irqchip_probe()` sorts MADT probe entries by subtype so RINTC/IMSIC/APLIC/PLIC come up in required order; `riscv_acpi_init_gsi_mapping()` parses MADT and `_GSB`; `arch_acpi_add_auto_dep()` derives dependencies from `_PRT` or `_CRS`.
- Dependencies: MADT RISC-V subtable types, ACPI device discovery by HID (`RSCV0001`, `RSCV0002`, `RSCV0006`), resource walking, and `acpi_scan_add_dep()`.
- Integration role: this is the RISC-V arch-specific layer that lets generic ACPI IRQ/resource consumers resolve GSIs back to interrupt-controller firmware nodes and order device probing accordingly.
- Risks: `riscv_acpi_register_ext_intc()` uses list insertion logic that depends on a `node` iterator after the search loop, which is fragile and appears unsafe when the list is empty; pending-range inference for controllers with unknown IRQ counts depends on later insert/update order being correct.
- Study notes: SYSMSI is handled differently from PLIC/APLIC because it has no MADT entries; `_GSB` is the namespace-side anchor used to bind ACPI handles to previously recorded GSI bases.
