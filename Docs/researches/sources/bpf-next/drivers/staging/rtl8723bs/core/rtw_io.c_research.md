# Research: sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_io.c

Source group: `group-003343-b5f0e1985042`
Grouped report: `Docs/researches/groups/group-003343-b5f0e1985042_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/core/rtw_io.c`
Purpose: thin adapter-facing I/O wrapper layer. It normalizes register and port access through per-interface function pointers and tracks persistent I/O error state.

- Important symbols/configuration: `rtw_read8/16/32()`, `rtw_write8/16/32()`, and `rtw_write_port()` simply dispatch into `adapter->iopriv.intf.io_ops`. `rtw_init_io_priv()` binds the adapter and interface device and calls the bus-specific `set_intf_ops()` initializer. `rtw_inc_and_chk_continual_io_error()` and `rtw_reset_continual_io_error()` manage the `dvobj_priv->continual_io_error` threshold counter.
- Dependencies: `struct io_priv`, `struct intf_hdl`, bus-specific `_io_ops`, and `adapter_to_dvobj()`.
- Integration role: all register-space users in this subset, including efuse code and command/event handling, rely on these wrappers rather than touching bus ops directly.
- Risks: wrappers assume `io_ops` function pointers are initialized and valid; no local null checks are present. Error normalization is asymmetric: reads return raw values, writes wrap status via `RTW_STATUS_CODE(ret)`.
- Study notes: this file is intentionally minimal. Real behavior lives behind `set_intf_ops()` and the bus-specific implementations, so this file is mainly the ABI boundary between core logic and transport.
