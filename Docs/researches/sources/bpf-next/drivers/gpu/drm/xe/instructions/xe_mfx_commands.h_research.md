# Research: sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_mfx_commands.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_mfx_commands.h`
Defines video-pipe/MFX command encoding helpers and a small set of concrete commands (`MFX_WAIT`, `CRYPTO_KEY_EXCHANGE`). It depends on `xe_instr_defs.h` and adds subtype/opcode/subopcode field layout for video packets. Integration role is specialized media command construction; visible risk is limited by the small surface area here.
