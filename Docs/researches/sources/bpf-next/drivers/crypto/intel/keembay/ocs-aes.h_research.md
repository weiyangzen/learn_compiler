# Research: sources/bpf-next/drivers/crypto/intel/keembay/ocs-aes.h

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/ocs-aes.h`
Purpose: shared declarations for the Keem Bay OCS AES/SM4 core and backend files.

Important symbols/configuration:
- Enums:
  - `enum ocs_cipher`
  - `enum ocs_mode`
  - `enum ocs_instruction`
- Device context: `struct ocs_aes_dev`
- DMA linked-list descriptor wrapper: `struct ocs_dll_desc`
- APIs for key setup, basic cipher op, GCM/CCM ops, DLL creation, IRQ handler.
- Inline `ocs_aes_bypass_op()` helper.

Dependencies:
- DMA mapping types, `struct crypto_engine`, completion, IRQ return types.

Integration role:
- Forms the internal ABI between `keembay-ocs-aes-core.c` and `ocs-aes.c`.

Risks:
- The bypass helper hardcodes `OCS_MODE_ECB`/`OCS_AES` with `OCS_BYPASS`; this is intentional but non-obvious without the backend semantics.

Study notes:
- `struct ocs_aes_dev` exposes only the shared state needed across layers: MMIO base, IRQ completion/error state, and crypto engine.
