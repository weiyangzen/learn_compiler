# Research: sources/bpf-next/include/crypto/chacha.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/chacha.h`
Purpose: common constants and helper APIs for ChaCha/XChaCha stream ciphers and HChaCha derivation. Key symbols/config: IV/key/block sizes, `chacha_state`, `chacha_block_generic()`, `hchacha_block{,_generic}()`, init helpers, `chacha_crypt()`, `chacha20_crypt()`, and `chacha_zeroize_state()`. Dependencies/integration: uses unaligned little-endian loads and supports multiple round counts. Risks/study notes: IV layout differs between ChaCha (`counter || nonce`) and XChaCha comments, and state zeroization is explicit rather than automatic.
