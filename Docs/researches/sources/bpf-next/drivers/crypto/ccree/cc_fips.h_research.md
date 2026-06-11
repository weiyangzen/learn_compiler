# Research: sources/bpf-next/drivers/crypto/ccree/cc_fips.h

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_fips.h`
- Purpose: config-gated public interface for the FIPS support.
- Important symbols: `enum cc_fips_status` bit values shared with TEE/REE signaling and the exported init/fini/handler/status functions.
- Integration role: allows the main driver and ISR path to call into FIPS support when `CONFIG_CRYPTO_FIPS` is enabled, while compiling to no-ops otherwise.
- Risks/study notes: these enum values are protocol bits written into `HOST_GPR0`/read from `GPR_HOST`, so they are externally significant beyond normal internal enums.
