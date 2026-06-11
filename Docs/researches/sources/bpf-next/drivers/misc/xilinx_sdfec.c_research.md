# Research: sources/bpf-next/drivers/misc/xilinx_sdfec.c

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/misc/xilinx_sdfec.c`
- Purpose: platform/misc driver for Xilinx SD-FEC16; exposes a misc char device with `ioctl()` and `poll()` so userspace can configure FEC mode, LDPC tables, IRQs, turbo settings, and read status/stats.
- Important symbols: large register map macros; `struct xsdfec_dev` holds MMIO base, clocks, config cache, IRQ/stat state, and poll waitqueue; `xsdfec_dev_ioctl()` is the control hub; `xsdfec_irq_thread()` converts ISR/ECC bits into driver state transitions like `XSDFEC_NEEDS_RESET` and `XSDFEC_PL_RECONFIGURE`.
- Dependencies/config: depends on DT properties such as `xlnx,sdfec-code`, stream width/word settings, optional IRQ, and named clocks; uses `uapi/misc/xilinx_sdfec.h` ABI, miscdevice, clock framework, `pin_user_pages_fast()`, and threaded IRQ APIs.
- Integration role: probe enables clocks, maps registers, parses DT, registers IRQ and miscdevice, then syncs software config with hardware; userspace can push LDPC register/table programming via `XSDFEC_ADD_LDPC_CODE_PARAMS` before starting the engine.
- Risks/study notes: heavy userspace-driven MMIO programming means correctness depends on register/value validation paths like `xsdfec_reg[0-3]_write()` and `xsdfec_table_write()`; only error/stat flags are spinlocked, so config/start-stop paths rely on simple state checks rather than broader serialization; good entry points to study are `xsdfec_add_ldpc()`, `xsdfec_irq_thread()`, and `xsdfec_probe()`.
