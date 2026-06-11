# Research: sources/bpf-next/drivers/fpga/dfl-fme-pr.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme-pr.c`
- Purpose: FME partial-reconfiguration management feature that creates child manager/bridge/region devices and services userspace PR ioctl requests.
- Important symbols: `fme_pr()` copies a `dfl_fpga_fme_port_pr` request from userspace, aligns buffer length to 4 bytes, allocates `fpga_image_info`, resolves the port’s `fpga_region`, and calls `fpga_region_program_fpga()`.
- Dependencies/integration: creates `dfl-fme-mgr`, `dfl-fme-bridge`, and `dfl-fme-region` platform children per implemented port using FME capability registers; private `struct dfl_fme` tracks region and bridge lists.
- Risks: userspace bitstream buffer is copied into `vmalloc` memory and then also attached to `region->info`, while local cleanup unconditionally `vfree()`s the buffer after programming; ownership/lifetime must therefore be understood through `fpga_region_program_fpga()` semantics not shown here.
- Study notes: after programming, any acquired bridges are explicitly released so userspace can manually disable/re-enable between runs.
