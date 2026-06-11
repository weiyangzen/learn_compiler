# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce.h

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/sun8i-ce.h`
Purpose: central ABI/header for the CE driver family, defining registers, algorithm IDs, per-SoC capability description, task descriptor layout, device/flow/request contexts, stats fields, and exported function prototypes. Important symbols: `struct ce_variant` captures cipher/hash/op support, length-unit quirks, clock requirements, ESR format, address-wording, and RNG IDs; `struct ce_task` is the hardware descriptor with SG arrays; `desc_addr_val()` encodes H616-style word addresses. Dependencies/integration: all CE `.c` files depend on these packed structures and constants matching hardware layout; CryptoAPI request sizing depends on `sun8i_*_reqctx` trailing fallback request placement. Risks/study notes: `alg_cipher`/`alg_hash` are `char[]` but use `0xFF` sentinels, which is portability-sensitive; packed descriptor/bit-semantic correctness is ABI-critical; request context comments make “keep at the end” layout constraints important for embedded fallback requests.
