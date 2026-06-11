# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/Makefile

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/chtls/Makefile`
- Purpose: builds the Chelsio TLS inline TOE driver.
- Important configuration: `obj-$(CONFIG_CRYPTO_DEV_CHELSIO_TLS) += chtls.o`; the module is composed from `chtls_main.o`, `chtls_cm.o`, `chtls_io.o`, and `chtls_hw.o`.
- Dependencies: extra include paths pull in CXGB4 driver headers and Chelsio crypto headers outside this directory.
- Integration role: this is the build glue that turns the TLS TOE pieces into one kernel object when the config symbol is enabled.
- Study notes: the include-path choice shows this code is tightly coupled to both Chelsio Ethernet offload and Chelsio crypto internals.
