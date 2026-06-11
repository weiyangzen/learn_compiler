# Research: sources/bpf-next/drivers/crypto/ccree/cc_pm.c

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_pm.c`
- Purpose: runtime power-management glue for the CryptoCell device.
- Important symbols: `cc_pm_suspend()` tears down register state, sets `HOST_POWER_DOWN_EN`, and disables the clock. `cc_pm_resume()` re-enables the clock, waits for reset completion, reinitializes registers, checks TEE FIPS status, and reloads hash constants into SRAM.
- Integration role: `cc_request_mgr.c` wraps request submission with `cc_pm_get()` / `cc_pm_put_suspend()` so hardware stays powered across queued and backlogged work.
- Dependencies: uses driver register helpers, clock APIs, reset completion logic, `cc_init_hash_sram()`, and `cc_tee_handle_fips_error()`.
- Risks: `cc_pm_resume()` ignores the return value of `cc_init_hash_sram()`, so SRAM reinitialization failure would be silent. Resume correctness depends on SRAM constants being rebuilt every time.
- Study notes: the PM layer does not re-register algorithms; it restores runtime device state only.
