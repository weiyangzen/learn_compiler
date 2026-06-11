# Research: sources/bpf-next/drivers/crypto/ccree/cc_fips.c

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_fips.c`
- Purpose: manages REE/TEE FIPS status synchronization and handles TEE-reported crypto errors via interrupt-deferred tasklet work.
- Important symbols: `struct cc_fips_handle`, `cc_get_tee_fips_status()`, `cc_set_ree_fips_status()`, notifier callback `cc_ree_fips_failure()`, tasklet `fips_dsr()`, and `cc_fips_init()/fini()`.
- Dependencies: Linux FIPS notifier chain, tasklets, `fips_enabled`, and MMIO helpers from `cc_driver.h`.
- Integration role: initialized during probe on newer hardware, triggered by `cc_isr()` when the GPR0 interrupt fires, and used at the end of probe to report REE self-test success to the TEE.
- Risks/study notes: `tee_fips_error()` can panic the kernel when `fips_enabled` is set; the visible `fips_dsr()` unmask path appears suspicious because it uses `CC_REG(HOST_IMR)` directly instead of reading the register value before masking/unmasking, which is worth validating.
