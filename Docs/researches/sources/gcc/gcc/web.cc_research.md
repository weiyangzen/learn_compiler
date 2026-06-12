# Research: sources/gcc/gcc/web.cc

## Purpose
`web.cc` implements the RTL `web` optimization pass, which splits independent live webs of a pseudo-register into separate pseudos. This increases the effectiveness of downstream register allocation and copy/induction optimizations.

## Important APIs/data structures
- Union-find core:
  - `web_entry_base::unionfind_root()`
  - `unionfind_union(web_entry_base *, web_entry_base *)`
- `struct web_entry : public web_entry_base`
  - extends each union-find node with an assigned replacement `rtx reg`.
- Construction helpers:
  - `union_match_dups`
  - `union_defs`
  - `entry_register`
  - `replace_ref`
- Pass class:
  - `class pass_web : public rtl_opt_pass`
  - `make_pass_web`

## Control flow
- The pass is an RTL pass gated on `optimize > 0 && flag_web`.
- `execute` prepares dataflow:
  - enables DF flags for pseudo-only analysis, EQ notes, pruned reaching defs, and deferred rescans;
  - adds the UD-chain problem and runs `df_analyze()`.
- It then assigns compact IDs to all pseudo uses and equal uses across the function.
- Three parallel data sets are allocated:
  - `def_entry` indexed by def id,
  - `use_entry` indexed by use id,
  - `used` indexed by physical pseudo number for allocation tracking and special uninitialized-use merging.
- Web construction has two major union phases:
  - `union_match_dups` unifies operands linked by `match_dup` constraints in machine descriptions;
  - `union_defs` unifies each use with all reaching defs, same-register equivalent uses, read-write defs, and uninitialized uses of the same pseudo.
- After equivalence classes are built, the pass rescans the instruction stream:
  - for each use/eq-use/def pseudo reference, find the union-find root;
  - assign either the original register or a fresh `gen_reg_rtx` via `entry_register`;
  - mutate the RTL location with `replace_ref` and request DF rescan.
- CLOBBER-only instructions are intentionally skipped so later passes can remove resulting dead artifacts.

## Dependencies
- RTL and dataflow infrastructure: `rtl.h`, `df.h`, `recog.h`, `insn-config.h`.
- Pass-manager integration through `tree-pass.h`.
- Uses recognition data (`recog_data`) and machine description operand metadata.

## Integration points
- Lives late enough in the RTL pipeline to rely on DF UD chains and machine-recognized operands.
- Produces new pseudos with `gen_reg_rtx`, so it directly affects register allocation pressure and later copy-propagation opportunities.
- Uses `TODO_df_finish` as pass cleanup, indicating the DF framework must be finalized after the rewrites.
- Dumps textual traces like `Web oldreg=... newreg=...` and `Updating insn ...` when `dump_file` is enabled.

## Risks
- The pass depends on exact `df_ref` bookkeeping and operand matching; stale or partial rescan behavior would corrupt later dataflow.
- `union_match_dups` already documents a known imprecision around memory operands versus address-register refs.
- Splitting pseudos changes register identity aggressively. Any missed tied-use/def relation could introduce incorrect code.
- Uninitialized-use merging is intentionally a quality and debug-stability hack; changes here can affect `-fcompare-debug` behavior.

## Test/build signals
- No selftests are embedded.
- Strong signals come from dataflow prerequisites and assertions: if DF or recog APIs change, this file breaks quickly.
- Debug dumps make it practical to validate behavior from RTL dumps even without dedicated unit tests.
