# Research: sources/bpf-next/drivers/net/dsa/qca/qca8k.h

Source group: `group-002374-c6a3426d862a`
Grouped report: `Docs/researches/groups/group-002374-c6a3426d862a_research.md`

## `sources/bpf-next/drivers/net/dsa/qca/qca8k.h`
Purpose: shared ABI/config header for the QCA8K family, defining register layout, bitfields, IDs, data structures, and cross-file prototypes.

- Important symbols: device IDs, register addresses/bitfields (`QCA8K_REG_*`, `QCA8K_PORT_*`, `QCA8K_ATU_*`, `QCA8K_VTU_*`, etc.), `struct qca8k_priv`, `struct qca8k_match_data`, `struct qca8k_mgmt_eth_data`, `struct qca8k_mib_eth_data`, `struct qca8k_pcs`, `struct qca8k_led`.
- Dependencies: regmap, GPIO, LEDs, DSA QCA tag format.
- Integration role: contract between `qca8k-8xxx.c`, `qca8k-common.c`, and optional LED code.
- Notable design: `qca8k_priv` centralizes transport state, DSA state, management-Ethernet synchronization, PCS objects, and LED objects. `qca8k_match_data` captures chip-family-specific MIB count and ops.
- Risks: many hardware encodings are macro-heavy and easy to misuse; typos become part of the API, e.g. `QCA8K_LED_BLINK_FREQ_SHITF` and `QCA8K_EGREES_*` spellings. `QCA8K_MIB_COUNT` values differ by chip family and must stay aligned with `ar8327_mib`.
- Study notes: treat this as the authoritative hardware/software boundary for QCA8K. Understanding this header makes the C files much easier to read.
