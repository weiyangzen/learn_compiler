# Research: sources/bpf-next/drivers/media/dvb-frontends/mt312_priv.h

Source group: `group-002118-c0071b0fc8c9`
Grouped report: `Docs/researches/groups/group-002118-c0071b0fc8c9_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mt312_priv.h`
- Purpose: MT312 private register map and chip-ID definitions.
- Important symbols: full `enum mt312_reg_addr` for QPSK/FEC/AGC/DiSEqC/monitor/control registers, plus `enum mt312_model_id` for VP310, MT312, and ZL10313.
- Dependencies/integration: central dependency for the implementation file’s raw register I/O helpers.
- Risks: some register aliases overlap numerically (`HW_CTRL = 84`, `MPEG_CTRL = 85` reuse numbers in the enum), which is intentional for chip-specific banks but can confuse static reading.
- Study notes: this header is essential when decoding `mt312_initfe()` and `mt312_set_frontend()` writes.
