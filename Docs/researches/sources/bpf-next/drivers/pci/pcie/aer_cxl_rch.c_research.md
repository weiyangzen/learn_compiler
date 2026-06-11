# Research: sources/bpf-next/drivers/pci/pcie/aer_cxl_rch.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/aer_cxl_rch.c`
- CXL-specific bridge between generic AER and RCH/CXL.mem error handling. It detects when RCEC internal errors really represent downstream CXL protocol errors and forwards them into device driver error callbacks.
- Key symbols: `is_cxl_mem_dev()` restricts handling to Device 0 Function 0 with `PCI_CLASS_MEMORY_CXL`; `cxl_rch_handle_error()` walks RCiEPs behind an RCEC on internal AER errors; `cxl_rch_enable_rcec()` unmasks RCEC internal-error bits only when CXL-capable endpoints exist.
- Dependencies: relies on AER-native ownership, `pcie_walk_rcec()`, `is_aer_internal_error()`, and driver `err_handler` callbacks. It is compiled only with `CONFIG_CXL_RAS` via stubs in `portdrv.h`.
- Risk/study notes: logic is intentionally narrow and spec-driven; if class/devfn assumptions do not match hardware presentation, errors will not be routed to CXL.mem drivers.
