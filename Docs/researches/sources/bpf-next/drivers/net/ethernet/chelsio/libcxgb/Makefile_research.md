# Research: sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/Makefile

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/libcxgb/Makefile`
- Purpose: builds the shared Chelsio helper library.
- Important configuration: `obj-$(CONFIG_CHELSIO_LIB) += libcxgb.o`; the library is split into `libcxgb_ppm.o` and `libcxgb_cm.o`.
- Dependencies: adds the sibling `cxgb4` directory to the include path.
- Integration role: this is reusable support code for multiple Chelsio consumers rather than a standalone driver.
- Study notes: the object split mirrors the code: one file for connection-management helpers, one for iSCSI PagePod management.
