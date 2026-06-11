# Research: sources/bpf-next/drivers/media/usb/dvb-usb/af9005-script.h

Source group: `group-002249-e0c7e05a2c9f`
Grouped report: `Docs/researches/groups/group-002249-e0c7e05a2c9f_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/af9005-script.h`
Purpose: Auto-generated AF9005 register initialization script extracted from a Windows driver blob and replayed during frontend init.

Important symbols/configuration:
- `typedef struct { u16 reg; u8 pos; u8 len; u8 val; } RegDesc;`
- `static RegDesc script[]`: ordered list of masked register writes. Entries contain address plus bitfield position/length, so callers use `af9005_write_register_bits()` rather than direct byte writes.

Dependencies:
- Consumed by `af9005_fe_init()` in `af9005-fe.c`.
- Implicitly depends on the AF9005 register map in `af9005.h`.

Integration role:
- Provides bulk demodulator configuration without encoding register values directly in `af9005-fe.c`.
- `af9005_fe_init()` also mines this array to cache the original FCW and unplug-threshold values for later restore during retune.

Risks:
- Generated from reverse-engineered binary data; semantic intent of most entries is undocumented.
- Stored as mutable `static` array rather than `static const`.
- Any mismatch between script contents and register definitions will be hard to diagnose because the script has no symbolic names.

Study notes:
- For understanding the driver, treat this as firmware-like data rather than logic.
- The header comment documents provenance and extraction steps, which matters for maintenance.
