# Research: sources/binutils-gdb/gas/config/te-vms.c

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-vms.c`
VMS utility implementation for DWARF file metadata: native VMS builds use RMS/QIO APIs to extract creation time, record format, size, and version, while non-VMS builds synthesize VMS timestamps from `stat(2)` and local timezone data. Important exported functions are `vms_dwarf2_file_time_name`, `vms_dwarf2_file_size_name`, and `vms_dwarf2_file_name`; they integrate through `te-vms.h` macros into generic DWARF emission. Risks are static/global buffers, path conversion complexity, approximate version/timestamp emulation on non-VMS hosts, and dependency on platform-specific struct members like `st_mtim` and `tm_gmtoff`.
