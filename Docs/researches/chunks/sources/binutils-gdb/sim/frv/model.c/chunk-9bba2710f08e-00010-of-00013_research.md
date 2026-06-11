## `sources/binutils-gdb/sim/frv/model.c` (partial chunk)

**Purpose**
This chunk is a large table of per-instruction timing/model wrappers for the FR-V simulator. Each `model_fr450_*` or `model_simple_*` function decodes operand fields from `ARGBUF`, computes a `referenced` bitmask, and forwards to a lower-level execution-cost helper such as `frvbf_model_fr450_u_exec`, `_trap`, `_check`, `_branch`, `_media_*`, or `frvbf_model_simple_u_exec`.

**Important symbols and structure**
- `SIM_CPU *current_cpu`, `SEM_ARG`, `ARGBUF`, `IDESC`: core simulator/model inputs.
- `SEM_ARGBUF ((SEM_ARG) sem_arg)`: converts semantic-execution argument to the decoded argument buffer.
- `#define FLD(f) abuf->fields.sfmt_*.f`: per-wrapper macro binding to the instruction-format struct for that opcode.
- `abuf->written` copied to `insn_referenced`: used as a bit source to decide whether specific operands/results participate in dependency accounting.
- Common local pattern:
  - initialize decoded operands to `-1`
  - fill only the fields relevant to the helper
  - set `referenced` bits conditionally or unconditionally
  - accumulate and return `cycles`

**Dependencies**
- Strongly coupled to decoded operand layouts in `abuf->fields.sfmt_*`; every wrapper assumes the right instruction-format variant.
- Strongly coupled to lower-level FR450/simple model helpers:
  - control/exception: `frvbf_model_fr450_u_exec`, `_trap`, `_check`, `_branch`
  - cache/TLB/system: `_ici`, `_dci`, `_dcf`, `_icpl`, `_dcpl`, `_icul`, `_dcul`, `_barrier`, `_membar`
  - media/FPU/accumulator paths: `_media_1` through `_media_7`, `_media_hilo`, `_media_dual_expand`, `_media_2_acc[_dual]`, `_media_4[_accg]`, etc.
  - fallback/simple core: `frvbf_model_simple_u_exec`
- The chunk visibly spans FR450-specific instructions and a separate “simple” model family.

**Integration role**
- This is the glue layer between decoded instruction semantics and architectural performance/resource modeling.
- It appears to classify instructions into modeling families:
  - traps/checks/branches
  - cache/TLB/barrier/system ops
  - floating-point and conditional floating-point ops
  - media/vector/ACC40/ACCG operations
  - simple scalar/load-store/ALU instruction model
- The `referenced` bitmask likely feeds hazard, dependency, or resource-usage accounting in the lower-level helpers.

**Risks**
- The file is highly repetitive; correctness depends on tiny differences in `sfmt_*`, selected operands, and bit positions. Manual edits are error-prone.
- `referenced` mapping is opaque and brittle. A wrong `(1 << n)` or wrong source field would silently skew cycle/dependency modeling.
- Many wrappers declare more operands than they populate; that is probably intentional, but it makes auditing harder.
- Visible oddities worth checking later, without asserting they are bugs:
  - `model_fr450_mdcutssi` uses `FLD (out_FRintkeven)` while assigning `out_FRintk`.
  - `model_fr450_mqsllhi` / `model_fr450_mqsrahi` load both `in_FRinti` and `in_FRintj` from `in_FRintieven`.
- The `model_simple_*` region mostly collapses many distinct opcodes onto `frvbf_model_simple_u_exec`, so simple-model fidelity is intentionally coarse.

**Study notes**
- Treat this as mostly generated dispatch code, not hand-crafted algorithmic logic.
- To understand an opcode, read four things together:
  - its `sfmt_*` operand layout
  - which `FLD(...)` members are extracted
  - how `referenced` bits are set from `abuf->written`
  - which `frvbf_model_*` helper family it calls
- The FR450 section is more semantically specialized; the `simple` section is largely uniform and useful as a contrast in model granularity.
