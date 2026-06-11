# Research: sources/bpf-next/tools/testing/selftests/drivers/sdsi/sdsi_test.py

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/sdsi/sdsi_test.py`
Purpose: pytest suite for Intel SDSi auxiliary-device sysfs files and mailbox behavior, including permissions, sizes, no-seek semantics, PCI removal behavior, and kmemleak checks. Important symbols: global discovery via `glob('/sys/bus/auxiliary/devices/intel_vsec.sdsi.*')`; `TestSDSiFilesClass` checks file presence/mode/ownership/size and `registers` seek behavior; mailbox test verifies `EOVERFLOW` for oversized writes; lock/removal tests expect `ENODEV` after unbind and optionally verify no kmemleak after module removal. Dependencies: auxiliary-device sysfs tree, root/module privileges, pytest, kmemleak/debugfs for leak test. Integration role: sysfs/UAPI black-box validation for the Intel SDSi driver stack. Risks/study notes: tests mutate live driver binding and modules mid-suite, so ordering and host isolation matter.
