# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atom.h

Source group: `group-001333-1ecd298d0a0d`
Grouped report: `Docs/researches/groups/group-001333-1ecd298d0a0d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atom.h`
- Central ATOM BIOS interface header defining ROM offsets, opcode/operand encodings, interpreter constants, `struct card_info`, and `struct atom_context`.
- Important symbols include the ATOM table pointer macros, operand kinds (`ATOM_ARG_*`), source alignment encodings, IIO opcodes, `ATOM_OP_EOT`, and the public APIs `amdgpu_atom_parse()`, `amdgpu_atom_execute_table()`, and the header parsers. It also pulls in `atom-types.h`, `atombios.h`, and `ObjectID.h`.
- Integration role: shared contract between ATOM consumers and the interpreter. Study note: `atom_context` owns scratch/register/IIO execution state, so callers using `amdgpu_atom_execute_table()` rely on its mutex and state-reset behavior.
