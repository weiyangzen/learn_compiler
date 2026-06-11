# Research: sources/bpf-next/include/linux/fpga/fpga-mgr.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/fpga/fpga-mgr.h`
- Purpose: core FPGA manager framework header for programming devices with bitstreams or scatter-gather images.
- Important symbols/config:
  - State machine `enum fpga_mgr_states`.
  - Image flags `FPGA_MGR_*`.
  - `struct fpga_image_info` describing firmware source, buffer/SGT layout, timeouts, region ID, overlay.
  - Compatibility ID struct and `struct fpga_manager_info`.
  - `struct fpga_manager_ops` lifecycle: parse header, write init, write/write_sg, complete, status/state, remove.
  - Registration, lookup, lock, and load APIs, including devm forms.
- Dependencies: mutexes, platform devices, scatter-gather types, optional OF overlay pointer.
- Integration role: central programming abstraction consumed by FPGA regions and low-level manager drivers.
- Risks: header/data sizing contracts are subtle (`initial_header_size`, `skip_header`, `header_size`, `data_size`); managers must maintain framework state transitions correctly or userspace-visible state becomes misleading.
- Study notes: compare this with bridge and region headers to see the three-layer FPGA framework model: manager programs, bridge isolates, region orchestrates.
