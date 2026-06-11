# Research: sources/bpf-next/drivers/nfc/microread/i2c.c

Source group: `group-002924-0e11d2a3338d`
Grouped report: `Docs/researches/groups/group-002924-0e11d2a3338d_research.md`

## `sources/bpf-next/drivers/nfc/microread/i2c.c`
- Purpose: I2C transport for the microread HCI driver. It handles simple length+CRC framing, threaded IRQ RX, retry on standby wakeup, and core probe/remove hookup.
- Important symbols/config: framing constants `MICROREAD_I2C_FRAME_*`, `MICROREAD_I2C_LLC_*`; `struct microread_i2c_phy`; transport ops `microread_i2c_write()/read()`, IRQ thread `microread_i2c_irq_thread_fn()`, and `microread_probe()` invocation with `LLC_SHDLC_NAME`.
- Integration/risk/study notes: the transport feeds raw HCI frames to the generic microread core. A visible correctness risk is `microread_i2c_remove_len_crc()`: `skb_trim(skb, MICROREAD_I2C_FRAME_TAILROOM)` trims the skb to length 1, not “remove 1 byte”, which appears inconsistent with the stated PHY write contract that the skb must not be altered.
