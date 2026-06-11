# Research: sources/bpf-next/lib/crypto/nh.c

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/nh.c`
Purpose: generic NH almost-universal hash used by Adiantum. Important symbols/config: `nh()` processes `NH_MESSAGE_UNIT` chunks into four parallel 64-bit sums and can delegate to `nh_arch()` when `CONFIG_CRYPTO_LIB_NH_ARCH` is enabled. Dependencies/integration: depends on `<crypto/nh.h>`, unaligned little-endian loads, and an optional arch backend included as `"nh.h"`. Risks/study notes: this is not a cryptographic hash by itself; message length is assumed chunk-aligned by the caller since the loop consumes whole `NH_MESSAGE_UNIT` blocks without tail handling.
