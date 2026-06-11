# Research: sources/bpf-next/drivers/fpga/fpga-mgr.c

Source group: `group-001302-ba50d0ec8ed0`
Grouped report: `Docs/researches/groups/group-001302-ba50d0ec8ed0_research.md`

## `sources/bpf-next/drivers/fpga/fpga-mgr.c`
- Purpose: Core FPGA manager framework. It standardizes image loading from firmware, linear buffers, or scatterlists, tracks manager state, exposes sysfs, and manages manager device registration.
- Important symbols: `fpga_mgr_load()`, `fpga_mgr_buf_load_*()` family, header parsing helpers, manager lookup/lock APIs, registration APIs `__fpga_mgr_register*()` and devm variants.
- Dependencies: Firmware loader, SG APIs, class/device core, and low-level manager ops (`write_init`, `write`, `write_sg`, `parse_header`, `write_complete`, `state`, `status`).
- Integration role: Central execution engine for all specific FPGA manager drivers in this directory. Region code calls into this file to actually push bitstreams.
- Risks: Header parsing is driver-defined and may require temporary copies for SG inputs; invalid `header_size` / `data_size` can cause early failure. The “fast path” differs depending on whether a manager implements `write` or `write_sg`.
- Study notes: The framework supports richer bitstream formats than a plain byte stream. `skip_header`, `initial_header_size`, and SG fallback behavior are the key extension points to understand manager-specific loaders.
