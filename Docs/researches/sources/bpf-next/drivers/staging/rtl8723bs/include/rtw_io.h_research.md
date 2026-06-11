# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_io.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_io.h`
- Purpose/role: generic register/bus I/O abstraction. `_io_ops` defines read/write callbacks for scalar, memory, interrupt, and port I/O; `struct intf_hdl` and `struct io_priv` attach these ops to an adapter; public helpers expose `rtw_read{8,16,32}`/`rtw_write*` and `rtw_init_io_priv`.
- Risks/study: this is the choke point for SDIO/MMIO access and error accounting (`rtw_inc_and_chk_continual_io_error`). Any contract change here fans out to all hardware access paths.
