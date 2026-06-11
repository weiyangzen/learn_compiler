## `sources/binutils-gdb/sim/frv/sem.c`

**Purpose:** This chunk is the tail of a large semantic-dispatch table plus the initializer that installs those semantic handlers into the simulator’s instruction-descriptor table. It does not implement instruction behavior directly; it binds opcode/index constants to per-instruction semantic functions.

**Important symbols/configuration:**
- `sem_fns[]`: array of `{ instruction_index, semantic_fn }` pairs. Each entry maps an `FRVBF_INSN_*` selector to `SEM_FN_NAME(frvbf, ...)`.
- `{ 0, 0 }`: sentinel terminator for the table walk.
- `SEM_FN_NAME(frvbf, init_idesc_table)(SIM_CPU *current_cpu)`: fills the current CPU’s `IDESC` table with semantic function pointers.
- `FAST_P`: compile-time split deciding whether to populate `idesc_table[..].sem_fast` or `idesc_table[..].sem_full`.
- `SEM_FN_NAME(frvbf, x_invalid)`: fallback handler installed when an instruction is not valid for the current machine.

**Dependencies visible here:**
- Simulator CPU/descriptor APIs: `SIM_CPU`, `IDESC`, `CPU_IDESC`, `CPU_MACH`, `MACH_NUM`.
- CGEN instruction metadata: `CGEN_INSN`, `CGEN_INSN_VIRTUAL_P`, `CGEN_INSN_MACH_HAS_P`.
- The `idata` field inside each `IDESC` entry must already point at decoded instruction metadata before this initializer runs.

**Integration role:**
- The long mapping list covers many ISA families in one table: integer ALU, loads/stores, branches/calls/traps, cache/TLB/system ops, FP ops, and FR-V media/DSP-style instructions.
- `init_idesc_table` is the bridge from static instruction metadata to runtime execution: for each instruction index, it selects the correct semantic callback for the active machine variant.
- Machine filtering is explicit: a handler is only installed if the instruction is virtual or supported by `mach_num`; otherwise execution is routed to `x_invalid`.

**Risks and maintenance concerns:**
- Table/index drift is the main risk: if an `FRVBF_INSN_*` constant, `idata` entry, or semantic function name changes out of sync, dispatch will silently bind the wrong behavior.
- `FAST_P` creates two execution paths (`sem_fast` vs `sem_full`); both need equivalent coverage elsewhere, but this chunk shows only the registration side.
- Validity depends on `idata` and machine metadata being correct. Bad `CGEN_INSN_MACH_HAS_P` data would misclassify instructions as executable or invalid.
- The table is large and repetitive, which suggests generation; hand edits would be error-prone.

**Study notes:**
- Treat this chunk as dispatch plumbing, not semantic logic.
- The naming scheme is useful for navigation: e.g. `cf*`, `nf*`, `fd*`, `mq*`, `cm*` appear to encode instruction families/variants, but their exact meaning is not provable from this chunk alone.
- If researching behavior, the next step is to find the actual `SEM_FN_NAME(frvbf, <op>)` definitions and the `IDESC`/`CGEN_INSN` setup path.
