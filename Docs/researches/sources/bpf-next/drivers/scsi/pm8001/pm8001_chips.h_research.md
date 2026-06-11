# Research: sources/bpf-next/drivers/scsi/pm8001/pm8001_chips.h

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_chips.h`
- **Purpose:** Low-level MMIO/PBAR helper layer for the PM8001 driver family.
- **Important symbols/config:** `pm8001_read_32`, `pm8001_write_32`, controller accessors `pm8001_cr32`/`pm8001_cw32`, generic MMIO helpers `pm8001_mr32`/`pm8001_mw32`, and `get_pci_bar_index()`.
- **Dependencies/integration:** Intended for use by the PM8001 HBA implementation files referenced in the Makefile; depends on `struct pm8001_hba_info` having an `io_mem[bar].memvirtaddr` mapping.
- **Risks:** `pm8001_read_32()` and `pm8001_write_32()` use raw pointer dereference rather than `readl`/`writel`, so they rely on normal memory semantics rather than explicit MMIO barriers. `pm8001_write_32()` also does pointer arithmetic on `void *`, which is a GNU C extension. `get_pci_bar_index()` hard-codes PCI config BAR offsets to internal indices.
- **Study notes:** Distinguish the raw-memory helpers from the barrier-aware MMIO helpers: that difference matters when tracking ordering assumptions in the PM8001 hardware interface code.
