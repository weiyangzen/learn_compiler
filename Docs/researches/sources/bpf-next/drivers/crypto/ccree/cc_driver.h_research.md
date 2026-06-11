# Research: sources/bpf-next/drivers/crypto/ccree/cc_driver.h

Source group: `group-001231-3c89a0b29c5f`
Grouped report: `Docs/researches/groups/group-001231-3c89a0b29c5f_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_driver.h`
- Purpose: shared driver-wide definitions for hardware revisioning, algorithm templates, request wrappers, register helpers, and the main `cc_drvdata`.
- Important symbols: `struct cc_drvdata`, `struct cc_crypto_alg`, `struct cc_alg_template`, `struct cc_crypto_req`, `struct async_gen_req_ctx`, and helpers like `drvdata_to_dev()`, `cc_ioread()/cc_iowrite()`, `cc_gfp_flags()`.
- Configuration constants: hardware revision enums, standards-body flags, interrupt masks, `MAX_MLLI_BUFF_SIZE`, `CC_CRA_PRIO`, DMA mask length, and conditional `set_queue_last_ind()`.
- Integration role: every major source file in this subset depends on this header for common state and hardware utility functions.
- Risks/study notes: several constants are hardware-capacity assumptions rather than generic limits; `set_queue_last_ind()` silently becomes a no-op on older revisions, so descriptor behavior is generation-sensitive.
