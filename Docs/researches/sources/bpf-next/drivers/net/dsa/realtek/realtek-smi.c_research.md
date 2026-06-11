# Research: sources/bpf-next/drivers/net/dsa/realtek/realtek-smi.c

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/realtek-smi.c`
Purpose: SMI bit-banged transport backend for Realtek switch families using GPIOs for a proprietary management protocol.

- Important symbols: `realtek_smi_start/stop`, `realtek_smi_write_bits/read_bits`, `realtek_smi_wait_for_ack`, `realtek_smi_read_reg`, `realtek_smi_write_reg`, `realtek_smi_probe/remove/shutdown`.
- Dependencies: GPIO descriptors, spinlocks, delays, platform driver model, shared `realtek_priv`/`rtl83xx` infrastructure.
- Integration role: supplies `reg_read`/`reg_write` callbacks for shared chip logic, and provides a special no-ACK writer for soft reset.
- Protocol model: toggles `mdc`/`mdio` lines manually, writes command/address/data bytes, and expects per-byte ACK bits. Timing is determined by `priv->variant->clk_delay`.
- Locking: low-level transfers run under `spin_lock_irqsave(&priv->lock)` because the transaction is GPIO-timed and must not be interleaved.
- Risks: depends on GPIO direction/value operations being reliable at the requested timing. ACK retry count is fixed and small. Any incorrect GPIO polarity or timing variant data breaks all access.
- Study notes: the explicit “no ACK on soft reset” path is a useful clue that upper layers may reset the chip by writing a register that immediately kills the transport response.
