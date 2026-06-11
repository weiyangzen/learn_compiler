# Research: sources/bpf-next/drivers/spmi/hisi-spmi-controller.c

Source group: `group-003313-409b9dba6478`
Grouped report: `Docs/researches/groups/group-003313-409b9dba6478_research.md`

## `sources/bpf-next/drivers/spmi/hisi-spmi-controller.c`
Purpose: HiSilicon 3670 SPMI controller platform driver implementing SPMI read/write command callbacks over MMIO registers.

Important symbols/configuration:
- Register layout macros: `SPMI_APB_SPMI_*`, `SPMI_CHANNEL_OFFSET`, `SPMI_SLAVE_OFFSET`.
- Transfer limits: `SPMI_CONTROLLER_MAX_TRANS_BYTES` and `SPMI_CONTROLLER_TIMEOUT_US`.
- Driver state: `struct spmi_controller_dev` with controller pointer, base, spinlock, and firmware-selected channel.
- Core ops: `spmi_read_cmd()`, `spmi_write_cmd()`, `spmi_controller_wait_for_done()`, `spmi_controller_probe()`.

Dependencies:
- Platform device + OF property `"hisilicon,spmi-channel"`.
- SPMI framework devres helpers: `devm_spmi_controller_alloc()` and `devm_spmi_controller_add()`.

Integration role:
- Supplies `read_cmd`/`write_cmd` callbacks to the generic SPMI core so child SPMI devices can transact through this controller.

Risks:
- Polling/`udelay()`-based completion with a 1 ms timeout may be sensitive to slow hardware or clocks.
- Manual endian conversion on 32-bit data windows is critical; mistakes would silently corrupt multi-byte payloads.
- Access is serialized with a spinlock, so long MMIO polls hold interrupts off.
- Error logging in the read path prints `bc + 1`, which looks suspicious relative to other length handling.

Study notes:
- The implementation supports up to 16-byte transfers by chunking through four 32-bit data registers.
- Probe uses `devm_ioremap()` on the raw resource start/size rather than the newer helper wrappers.
