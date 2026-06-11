# Research: sources/bpf-next/drivers/i3c/master/adi-i3c-master.c

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/master/adi-i3c-master.c`
- Purpose: Analog Devices I3C master-controller driver for an AXI-backed IP block.
- Important symbols/config: register map around `REG_CMD_FIFO`, `REG_CMDR_FIFO`, `REG_IBI_FIFO`, `REG_DEV_CHAR`; transfer objects `adi_i3c_cmd`/`adi_i3c_xfer`; DAA state in `master->daa`; IBI routing via `master->ibi.slots`.
- Dependencies: I3C core/master ops, ADI AXI version macros, clock framework, platform IRQ/MMIO, and internal FIFO helpers from `../internals.h`.
- Integration role: implements the required master ops (`bus_init`, `do_daa`, transfers, CCCs, attach/detach, IBI lifecycle) and registers through `i3c_master_register()`. It also mirrors device info into per-device hardware characteristics with `REG_DEV_CHAR`.
- Risks: command queue completion handling assumes FIFO response order via `ncmds_comp`; DAA discovery ignores return codes from `i3c_master_add_i3c_dev_locked()` and `i3c_master_defslvs_locked()`; `adi_i3c_master_get_rr_slot()` ignores `dyn_addr` and simply allocates the first free hardware slot; the version check calls `dev_err_probe()` but does not return immediately.
- Study notes: the driver uses the generic IBI pool from the core; `adi_i3c_master_upd_i3c_scl_lim()` derives hardware speed grade from discovered device max data-speed CCCs; timeout handling resets `REG_ENABLE` and masks interrupts to abort in-flight transfers.
