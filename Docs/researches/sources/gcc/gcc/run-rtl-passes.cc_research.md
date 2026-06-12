# Research: sources/gcc/gcc/run-rtl-passes.cc

## Purpose
`run-rtl-passes.cc` provides a narrow entry point for executing GCC backend RTL passes directly from a frontend-produced function, bypassing the usual cgraph-driven compilation driver. It exists to bootstrap or resume backend processing from a selected pass boundary.

## Important APIs/Data Structures
- `run_rtl_passes(char *initial_pass_name)` is the sole exported function.
- Uses current-function global state through `cfun`, global pass manager access through `g->get_passes()`, and pass objects `opt_pass`.
- Touches backend-global resources such as `max_regno`, `reg_obstack`, `debug_hooks`, and section state.

## Control Flow
- The function stores ownership of `initial_pass_name` in `cfun->pass_startwith` and synchronizes `max_regno` from `max_reg_num()`.
- It performs backend setup normally handled by `cgraphunit.cc`: switches to `text_section` and emits `debug_hooks->assembly_start`.
- If `initial_pass_name` is non-null, it assumes frontend code wants to resume at a named RTL pass rather than from full expansion:
  - Under `INSN_SCHEDULING`, it initializes scheduling attributes.
  - It initializes the default bitmap obstack and `reg_obstack`.
  - It fetches `rest_of_compilation` from the global pass manager, asserts it exists, and executes that pass list on `cfun`.
  - It then fetches and executes `clean_slate`, followed by releasing `reg_obstack`.
- If `initial_pass_name` is null, it skips the rest-of-compilation path and executes only `clean_slate`.
- Finally it marks `cfun->curr_properties |= PROP_rtl` and frees `initial_pass_name`.

## Dependencies
- Includes frontend/backend bridge headers: `target.h`, `rtl.h`, `function.h`, `basic-block.h`, `tree-pass.h`, `context.h`, `pass_manager.h`, `bitmap.h`, `df.h`, `regs.h`, `output.h`, `debug.h`, `insn-attr-common.h`, and `insn-attr.h`.
- Relies on globals/functions such as `switch_to_section`, `text_section`, `execute_pass_list`, `bitmap_obstack_initialize`, and `bitmap_obstack_release`.

## Integration Points
- Frontends or experimental entry paths can call `run_rtl_passes` after producing a `cfun` that is ready for backend RTL processing.
- The function reuses the standard pass manager's `rest_of_compilation` and `clean_slate` lists rather than defining a parallel backend pipeline.
- `cfun->pass_startwith` acts as the handshake with pass scheduling logic for partial-pipeline execution.

## Risks
- The function assumes the frontend has already prepared enough function state for backend execution; missing expand-time initialization may cause latent failures in downstream passes.
- Setup is intentionally narrower than the normal compilation driver. If cgraph or surrounding pipeline responsibilities change, this entry point can drift out of sync.
- Ownership of `initial_pass_name` is transferred and always freed, so callers must allocate it compatibly and must not reuse it after the call.

## Test/Build Signals
- `gcc_assert` checks ensure both `rest_of_compilation` and `clean_slate` pass lists exist.
- Breakage here would likely show up in frontend-driven backend integration tests rather than unit-style tests, especially for flows that resume from a named RTL pass.
