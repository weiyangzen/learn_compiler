# Research: sources/gcc/gcc/target-insns.def

## Purpose

`target-insns.def` enumerates public target instruction pattern names that GCC backends may provide when no mode-specific optab split is required. It is a declarative registry used to generate typed interfaces around named `.md` instruction patterns such as calls, prologues, stack probes, OpenACC/OpenMP SIMT helpers, and assorted control-flow or memory primitives.

## Important APIs/data structures

- The core metaprogramming entry `DEF_TARGET_INSN(name, prototype)`, invoked once per public pattern.
- Pattern names covering major backend services, including:
  - function entry/exit and calls: `prologue`, `epilogue`, `call`, `call_value`, `sibcall`, `return`, `simple_return`
  - stack/runtime support: `allocate_stack`, `probe_stack`, `check_stack`, `builtin_setjmp_*`, `builtin_longjmp`
  - memory/control helpers: `clear_cache`, `memory_barrier`, `mem_thread_fence`, `prefetch`, `tablejump`, `indirect_jump`
  - parallel/offload helpers: `oacc_*` and `omp_simt_*`
- Prototype conventions: required operands are named `x0`, `x1`, and so on; optional ignorable operands use `optN`; operand-less patterns use `(void)`.

## Control flow

The file itself contains no executable control flow. It is consumed by other code through repeated inclusion with different definitions of `DEF_TARGET_INSN`, allowing GCC to generate declarations, enums, wrappers, or validation tables from the single list. The surrounding logic distinguishes this registry from optab-driven instruction selection: if operand mode matters, the instruction should not live here and should instead be modeled through an optab.

## Dependencies

- Depends on includers to define `DEF_TARGET_INSN` before inclusion.
- Prototypes assume the GCC RTL type `rtx`.
- Semantic meaning of each entry depends on matching `.md` machine description pattern names and on documentation in `md.texi`.

## Integration points

- Connects generated C/C++ interfaces to backend machine descriptions by providing the authoritative list of public pattern names.
- Used where GCC wants a typed, named pattern interface without mode-dispatch machinery.
- Interacts with instruction selection and expansion code that probes whether a backend provides one of these named patterns.

## Risks

- The file is purely declarative, so mismatches between a listed name/prototype and the actual `.md` pattern shape will surface only in generated code or backend expansion failures.
- Adding a pattern here when operand modes matter would create an interface that is too coarse and can obscure target-specific distinctions that should be expressed with optabs.
- Optional operands are protocol-based rather than strongly enforced; callers and backend patterns must agree on which operands may be ignored.

## Test/build signals

- Generated-code compilation is the first signal that the `DEF_TARGET_INSN` list matches the expectations of its consumers.
- Backend build and runtime expansion tests for prologue/epilogue, call, stack probing, and accelerator patterns indirectly validate the entries here.
- Machine description changes that rename or reshape public patterns should trigger corresponding regeneration or compile failures if this registry falls out of sync.
