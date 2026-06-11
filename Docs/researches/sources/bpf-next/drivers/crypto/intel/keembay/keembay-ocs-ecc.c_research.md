# Research: sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-ecc.c

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-ecc.c`
Purpose: Keem Bay OCS ECC Crypto API driver for ECDH over NIST P-256 and P-384 using `crypto_engine`.

Important symbols/configuration:
- Device context: `struct ocs_ecc_dev`
- Transform context: `struct ocs_ecc_ctx` with selected curve and private key.
- MMIO instruction constants: `OCS_ECC_INST_*`, register offsets, op-size selectors.
- Core operations:
  - `kmb_ecc_point_mult()` for scalar-point multiplication in hardware.
  - `kmb_ecc_do_scalar_op()` for modular mul/add/pow helpers.
- Key validation/generation:
  - `kmb_ecc_is_key_valid()`
  - `kmb_ecc_gen_privkey()`
  - `kmb_ocs_ecc_is_pubkey_valid_partial()` / `_full()`
- Crypto API hooks:
  - `kmb_ocs_ecdh_set_secret()`
  - `kmb_ocs_ecdh_generate_public_key()`
  - `kmb_ocs_ecdh_compute_shared_secret()`

Dependencies:
- Kernel ECC helpers (`ecc_curve`, `ecc_point`, `vli_*`, `ecc_swap_digits`).
- `crypto_ecdh_decode_key()`, `crypto_stdrng_get_bytes()`, `crypto_engine`.
- Platform IRQ/MMIO and OF matching.

Integration role:
- Registers two KPP algorithms:
  - `ecdh-nist-p256-keembay-ocs`
  - `ecdh-nist-p384-keembay-ocs`
- Offloads point multiplication but still uses software-side validation and key marshaling.

Risks:
- `kmb_ocs_ecc_find_dev()` uses `list_first_entry()` without an empty-list check under the lock; it assumes probe has already populated the global device list.
- Shared-secret output truncates to `req->dst_len` if shorter than the coordinate size; that matches the code’s behavior but callers must size buffers correctly.
- Public-key validation uses multiple hardware scalar ops, so failure handling and zeroization matter for robustness.

Study notes:
- The driver implements stronger verification than simple on-curve checks: generated public keys go through full SP800-56A validation including `nQ == infinity`.
- Private keys are stored byte-swapped into internal digit format with `ecc_swap_digits()`.
