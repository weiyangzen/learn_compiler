# Research: sources/bpf-next/drivers/peci/controller/peci-npcm.c

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/peci/controller/peci-npcm.c`
Purpose: platform PECI host-controller driver for Nuvoton NPCM SoCs; it translates `peci_controller_ops.xfer` calls into MMIO register programming plus IRQ/completion-based command completion.

Important symbols/configuration: `struct npcm_peci` holds regmap/clk/irq/completion/spinlock state; `npcm_peci_xfer()` polls `NPCM_PECI_CTRL_START_BUSY`, writes address/length/command/data, starts transfer, waits up to `cmd_timeout_ms`; `npcm_peci_irq_handler()` accumulates `DONE/CRC/ABRT` bits into `priv->status` and completes the transfer; defaults are `NPCM_PECI_CMD_TIMEOUT_MS_DEFAULT=1000`, host-negotiated bit rate `15`, pull-down `0`. Device matching is via `nuvoton,npcm750-peci` and `nuvoton,npcm845-peci`.

Dependencies: Linux regmap, platform IRQ/MMIO helpers, clock framework, completions/spinlocks, and the PECI core `devm_peci_controller_add()` API.

Integration role: this is the hardware backend under the generic PECI bus; after probe it registers one PECI controller device, which the core then scans for PECI targets.

Risks: TX/RX buffer lengths are only masked to 7 bits here and rely on higher layers for bounds; IRQ handler ORs status across interrupts, so stale status handling depends on `priv->status = 0` before start; timeout/error paths do not attempt controller reset. Note the `NPCM_INTCR3_*` definitions are present but unused in this file.

Study notes: follow the transfer lifecycle across `npcm_peci_xfer()`, the IRQ handler, and `request.c` retry logic; the driver treats only pure `DONE` as success and converts any other accumulated status to `-EIO`.
