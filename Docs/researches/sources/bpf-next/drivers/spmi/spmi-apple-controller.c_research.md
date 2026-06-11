# Research: sources/bpf-next/drivers/spmi/spmi-apple-controller.c

Source group: `group-003313-409b9dba6478`
Grouped report: `Docs/researches/groups/group-003313-409b9dba6478_research.md`

## `sources/bpf-next/drivers/spmi/spmi-apple-controller.c`
Purpose: Apple SoC SPMI controller driver with a compact register interface and polling-based TX/RX FIFO handling.

Important symbols/configuration:
- Registers: `SPMI_STATUS_REG`, `SPMI_CMD_REG`, `SPMI_RSP_REG`.
- Status bit: `SPMI_RX_FIFO_EMPTY`.
- Driver state: `struct apple_spmi { void __iomem *regs; }`.
- Helpers/ops: `apple_spmi_pack_cmd()`, `apple_spmi_wait_rx_not_empty()`, `spmi_read_cmd()`, `spmi_write_cmd()`, `apple_spmi_probe()`.

Dependencies:
- Platform device + OF compatibles `"apple,t8103-spmi"` and `"apple,spmi"`.
- `readl_poll_timeout()` via `poll_reg` macro.
- SPMI devres helpers.

Integration role:
- Provides Apple-specific command packing and FIFO protocol while registering as a standard `spmi_controller`.

Risks:
- `apple_spmi_pack_cmd()` uses `opc | sid << 8 | saddr << 16 | (len - 1) | (1 << 15)`; the `(len - 1)` placement is non-obvious and worth cross-checking against hardware docs.
- `while ((j < 4) & (i < len))` uses bitwise `&` instead of logical `&&`; it still evaluates truthily for booleans but is unusual and worth scrutiny.
- No explicit locking appears around command/data FIFO access, so correctness assumes serialized framework usage or controller tolerance.

Study notes:
- Read and write are symmetric: issue command, then consume or produce 32-bit words in little chunks.
- Error handling is intentionally thin; this file is much smaller than the HiSilicon/MediaTek backends.
