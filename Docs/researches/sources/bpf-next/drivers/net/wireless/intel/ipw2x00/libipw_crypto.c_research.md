# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_crypto.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_crypto.c`
Purpose: registry/lifecycle manager for pluggable `libipw` crypto algorithms and per-device crypt contexts.
Important symbols/configuration: global algorithm list `libipw_crypto_algs`; `libipw_crypt_info_init/free`; delayed teardown path via `crypt_deinit_list`, `crypt_deinit_timer`, `libipw_crypt_delayed_deinit`; registration APIs and built-in `"NULL"` crypto ops.
Dependencies: `libipw.h`, module refcounting, spinlocks, timers, slab allocation.
Integration role: lets `libipw_wx.c` and TX/RX paths attach WEP/TKIP/CCMP implementations by name while deferring deinit until outstanding encrypt/decrypt users drop their `refcnt`.
Risks/study notes: timer-driven delayed free is the main safety mechanism around concurrent RX/TX crypto use; teardown correctness depends on callers incrementing `refcnt`; registry lookups are name-based and linear; `libipw_crypto_exit()` asserts the registry is empty with `BUG_ON`.
