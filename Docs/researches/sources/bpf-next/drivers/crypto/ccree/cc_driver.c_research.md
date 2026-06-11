# Research: sources/bpf-next/drivers/crypto/ccree/cc_driver.c

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_driver.c`
- Purpose: top-level platform driver for ARM CryptoCell REE, responsible for hardware identification, resource setup, PM/clocking, IRQ handling, subsystem init order, and teardown.
- Important symbols: `struct cc_hw_data` hardware-match table, `init_cc_resources()` probe-time bring-up, `cc_isr()` interrupt handler, `init_cc_regs()/fini_cc_regs()`, and `cc_get_default_hash_len()`.
- Dependencies: platform/OF/PM/clock infrastructure plus all driver submodules (`request_mgr`, `buffer_mgr`, `hash`, `cipher`, `aead`, `sram_mgr`, `debugfs`, `fips`).
- Integration role: this is the orchestration point; probe allocates `cc_drvdata`, validates hardware identity, configures cache/shareability policy, initializes managers, then registers crypto algorithms.
- Configuration: module params `dump_desc`, `dump_bytes`, and `sec_disable` change logging and security-function exposure; algorithm registration is also gated by `std_bodies` and hardware revision.
- Risks/study notes: bring-up/teardown order is coupled across subsystems and must stay mirrored; interrupt masking differs across hardware generations; security-disabled mode changes both available algorithms and completion-mask behavior; `pm_runtime_get_sync()` error handling is careful but central to probe correctness.
