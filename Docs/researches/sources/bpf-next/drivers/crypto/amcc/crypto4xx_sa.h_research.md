# Research: sources/bpf-next/drivers/crypto/amcc/crypto4xx_sa.h

Source group: `group-001221-eb236b6163f5`
Grouped report: `Docs/researches/groups/group-001221-eb236b6163f5_research.md`

## `sources/bpf-next/drivers/crypto/amcc/crypto4xx_sa.h`
Purpose: defines the dynamic Security Association and state-record formats consumed by the PPC4xx packet engine. Important symbols: `dynamic_sa_ctl`, `sa_command_0`, `sa_command_1`, SA content constants (`SA_AES*_CONTENTS`, `SA_AES_GCM_CONTENTS`, `SA_HASH160_CONTENTS`), and helpers `get_dynamic_sa_offset_state_ptr_field()`, `get_dynamic_sa_key_field()`, and `get_dynamic_sa_inner_digest()`. Dependencies/integration: `crypto4xx_alg.c` fills these structures to select cipher/hash mode, IV/load-save behavior, digest length, and key layout; `crypto4xx_core.c` copies them into per-request shadow SA memory. Risks/study notes: this is the key hardware-control contract for cipher/AEAD correctness; the helper-derived offsets are essential because the SA format is variable-length and mode-dependent.
