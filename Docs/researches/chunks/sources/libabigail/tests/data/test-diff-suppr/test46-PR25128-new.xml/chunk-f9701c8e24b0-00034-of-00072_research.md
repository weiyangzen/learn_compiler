## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a large libabigail ABI XML test fixture, apparently the “new” side of a suppression/diff regression test. The visible content records exported ABI declarations from an Android/common Linux kernel build, grouped by `<abi-instr>` translation units with 64-bit address size and `LANG_C89`.

Important visible ABI areas include:

- Hisilicon clock/reset exports: `hisi_clk_register_phase`, divider/gate helpers, `clk_register_hisi_phase`, `hisi_reset_init`, `hisi_reset_exit`.
- DMA engine ABI: large public structs from `include/linux/dmaengine.h` such as `dma_chan`, `dma_device`, `dma_async_tx_descriptor`, `dma_slave_config`, plus many exported functions including `dma_request_chan`, `dma_async_device_register`, `dmaengine_get_unmap_data`, and `dma_wait_for_async_tx`.
- OF DMA ABI: `of_dma_controller_register/free`, `of_dma_router_register`, `of_dma_request_slave_channel`, xlate helpers.
- Qualcomm SoC ABI: `cmd_db_*` functions and `rpmh_write*`, `rpmh_flush`, `rpmh_invalidate`, with enums like `cmd_db_hw_type` and `rpmh_state`.
- Virtio ABI: `virtio_driver`, virtio device registration/config helpers, and extensive virtqueue/vring functions from `virtio_ring.c`.
- Reset framework ABI: `reset_control`, `reset_controller_dev`-related functions, lookup structs, reset get/put/assert/deassert/status APIs.
- TTY subsystem ABI: exported functions across `tty_io.c`, `tty_ioctl.c`, `tty_ldisc.c`, `tty_buffer.c`, `tty_port.c`, `tty_mutex.c`, `tty_baudrate.c`, `tty_jobctrl.c`, `sysrq.c`, and `hvc_console.c`.
- Serial core ABI begins at the end of the chunk, exposing `uart_port`, `uart_ops`, `uart_driver`, `serial_rs485`, `serial_iso7816`, and related callback pointer types.

The file depends heavily on libabigail’s internal XML schema concepts: `type-id-*` references, `<class-decl>`, `<function-decl>`, `<function-type>`, `<pointer-type-def>`, `<qualified-type-def>`, `<enum-decl>`, and `<array-type-def>`. The declarations are cross-linked by opaque type IDs rather than repeated full C type names, so edits must preserve referential consistency.

Integration-wise, this fixture is likely consumed by libabigail test tooling to compare ABI XML documents and verify suppression behavior for PR25128. The test value is in exact symbol names, type layouts, offsets, sizes, source paths, and ELF symbol IDs.

Risks and study notes:

- This is generated ABI data, not hand-authored source; manual edits are fragile.
- Struct layout fields such as `size-in-bits` and `layout-offset-in-bits` are ABI-significant.
- Function signatures are ABI-significant even when parameter names are only documentary.
- The visible symbol `dmaenginem_async_device_register` looks unusual compared with `dma_async_device_register`; do not “fix” it without checking the paired test expectation.
- The chunk starts and ends mid-file, so no conclusions should be drawn about document root, namespaces, earlier type definitions, or trailing serial-core declarations beyond what is visible.
