# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_pci_id_tbl.h

Source group: `group-002437-272e10c7145f`
Grouped report: `Docs/researches/groups/group-002437-272e10c7145f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/t4_pci_id_tbl.h`
- Purpose: macro-generated PCI device ID table source shared across drivers/functions, so the product list is maintained once and instantiated with different PCI function encodings.
- Important symbols/configuration: required metaprogramming hooks `CH_PCI_DEVICE_ID_FUNCTION`, `CH_PCI_ID_TABLE_ENTRY`, `CH_PCI_DEVICE_ID_TABLE_DEFINE_END`, optional `CH_PCI_DEVICE_ID_FUNCTION2`, helper `CH_PCI_ID_TABLE_FENTRY`, and the full T4/T5/T6 device-ID list.
- Dependencies: this header is intentionally not standalone; callers must predefine the table-construction macros before inclusion.
- Integration role: lets PF/VF-specific driver code derive a correct `pci_device_id` table from one shared SKU catalog. The `0xVFPP` encoding scheme is documented here and drives the `| ((FUNCTION) << 8)` transformation.
- Risks: inclusion-order sensitive and compile-time fragile if required macros are missing. Because function bits are synthesized, an incorrect `CH_PCI_DEVICE_ID_FUNCTION` silently yields the wrong match table. Product comments are uneven, especially for T6.
- Study notes: this is pure preprocessor data plumbing, not runtime logic. Read it as a template that expands into one or two table entries per SKU.
