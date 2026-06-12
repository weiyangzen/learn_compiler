# Research: sources/gcc/gcc/genautomata.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2da7384973ff_0001: lines 1-8389
- chunk_5f4d2e8c28bd_0002: lines 8390-9687

## Synthesized Findings

### chunk_2da7384973ff_0001 lines 1-8389

# Chunk Research: chunk_2da7384973ff_0001

Source path: `sources/gcc/gcc/genautomata.cc`
Line range: 1-8389

## Scope

This chunk is the main body of GCC's pipeline hazard description translator through the beginning of generated latency-function output. It defines the internal representation for machine-description automata, parses `define_cpu_unit`, `define_query_cpu_unit`, `define_bypass`, `define_automaton`, `automata_option`, reservation, and instruction-reservation RTL records, validates the description, transforms reservation regexps, builds NDFA/DFA automata, optionally minimizes them, computes instruction equivalence classes, and emits most generated pipeline hazard recognizer tables and core state-transition helpers.

The chunk begins with file-level design notes and includes, then defines global options and IR node types. It ends inside `output_internal_insn_latency_func`, after opening the nested switch for bypass-specific latency cases. The remaining emitted latency logic and top-level driver functions are outside this chunk.

## APIs And Entry Points

The parser-facing APIs visible here are the `gen_*` functions called from `genattrtab.cc`: `gen_cpu_unit`, `gen_query_cpu_unit`, `gen_bypass`, `gen_excl_set`, `gen_presence_set`, `gen_final_presence_set`, `gen_absence_set`, `gen_final_absence_set`, `gen_automaton`, `gen_automata_option`, `gen_reserv`, and `gen_insn_reserv`. Each accepts `md_rtx_info *`, extracts fields with `XSTR`, `XINT`, and `XEXP`, allocates a `struct decl` or variable-sized decl/regexp node on the IR obstack, validates simple string syntax, and appends the result to the global `decls` vector.

The main internal checking API in this range is `check_all_description`. It calls `process_decls`, `check_automaton_usage`, `process_regexp_decls`, `check_usage`, `check_loops_in_regexps`, and then `evaluate_max_reserv_cycles` if no errors have been recorded. This establishes declaration tables, unit and reservation identity, bypass links, exclusion/presence/absence constraints, use flags, cycle bounds, and the global maximum reservation length used by state bitsets.

The main automaton-building API in this range is `create_automata`. It creates pseudo instruction declarations, transforms instruction regexps, distributes units to automata, constructs per-automaton `ainsn` lists, builds alt states, builds NDFA/DFA graphs, optionally minimizes them, enumerates states, and assigns instruction equivalence classes. The lower-level phases include `make_automaton`, `NDFA_to_DFA`, `minimize_DFA`, `enumerate_states`, and `set_insn_equiv_classes`.

The output APIs visible through line 8389 include table and helper emitters such as `output_chip_definitions`, `output_translate_vect`, `output_trans_table`, `output_min_issue_delay_table`, `output_dead_lock_vect`, `output_reserved_units_table`, `output_tables`, `output_max_insn_queue_index_def`, `output_internal_min_issue_delay_func`, `output_internal_trans_func`, `output_dfa_insn_code_func`, `output_trans_func`, `output_min_issue_delay_func`, `output_dead_lock_func`, `output_reset_func`, `output_min_insn_conflict_delay_func`, `output_default_latencies`, and the beginning of `output_internal_insn_latency_func`.

## Control Flow

Declaration parsing is append-only: the `gen_*` routines create raw IR nodes before full semantic validation. Comma-separated lists and reservation strings are parsed with `get_str_vect`, `next_sep_el`, and `n_sep_els`, where the parser can optionally ignore separators inside parentheses. Reservation parsing has precedence layers: sequence `,`, alternative `|`, parallel/all-of `+`, repetition `*`, and atoms or parenthesized subexpressions.

Validation is table-driven and multi-pass. `process_decls` first records automata, then validates insn latencies and unit/reservation uniqueness, resolves named automata, expands bypass glob patterns via `fnmatch`, and finally processes exclusion, presence, and absence relations. `process_regexp` resolves names inside regexps, converting unresolved unit-looking nodes to `rm_reserv` nodes when they name `define_reservation` declarations. `check_loops_in_regexps` then recursively detects reservation-definition cycles with a pass number marker.

Regexp transformation substitutes reservation definitions, expands repeats, flattens nested same-kind operators, and distributes alternatives until no transform applies. The resulting instruction reservation form has no `rm_reserv` or `rm_repeat` nodes and lifts `|` alternatives to the top level. This normalized shape is a hard precondition for later alt-state construction and unit-to-automata distribution checks.

Automaton construction uses bitset state reservations. `make_automaton` starts from the empty state, tries each first representative of same-reservation instruction classes, unions nonconflicting instruction reservations into state reservations, masks irrelevant units/cycles, and adds an advance-cycle transition. If `ndfa_flag` is unset, it stops after the first successful alternative for an instruction. `NDFA_to_DFA` groups outgoing arcs by instruction, creates compound states for multiple destinations, and optionally adds collapse-NDFA transitions when `collapse_flag` is set.

DFA minimization computes an initial partition by number of outgoing arcs and query-unit presence signature, then iteratively partitions classes by destination equivalence numbers until stable. Equivalent states are merged into compound states, arcs are rewired through each state's `equiv_class_state`, and `new_cycle_p` is marked from advance-cycle arcs.

Output control flow first emits per-automaton tables, then emits generated helper functions that query or update a `DFA_chip` state struct. Transition lookup can use either full state-by-insn vectors or comb/check/base vectors depending on `comb_vect_p`. The generated `state_transition` treats `insn == 0` as cycle advance and, when enabled, `const0_rtx` as NDFA collapse.

## State

Most persistent state is global and phase-sensitive. The IR obstack `irp` owns almost all parser, checker, and generator nodes; `decls` temporarily collects declarations before a `description` object stores them. The `description` object tracks declaration counts, unit/query/insn counts, max reservation cycles, and the linked list of generated automata.

Options are stored in globals: `ndfa_flag`, `collapse_flag`, `no_minimization_flag`, `no_comb_flag`, `split_argument`, `time_flag`, `stats_flag`, `v_flag`, `progress_flag`, and `w_flag`. Output state is stored in `output_file`, optional description-file globals, and many emitted-name macros such as `STATE_TYPE_NAME`, `TRANSITION_FUNC_NAME`, and `DFA_INSN_CODE_FUNC_NAME`.

Core IR nodes are `unit_decl`, `bypass_decl`, `automaton_decl`, relation declarations, `reserv_decl`, `insn_reserv_decl`, `regexp`, `state`, `arc`, `alt_state`, `ainsn`, `automaton`, `automata_list_el`, and `state_ainsn_table`. Many fields are intentionally filled in later phases, for example `unit_decl::unit_num`, `automaton_decl::corresponding_automaton`, `insn_reserv_decl::transformed_regexp`, `state::presence_signature`, and `automaton::trans_table`.

Hash tables maintain name and structural interning: `automaton_decl_table`, `insn_decl_table`, `decl_table`, `state_table`, and `automata_list_table`. Free lists recycle `alt_state`, `state`, `arc`, and `automata_list_el` nodes, but backing memory remains obstack-owned except for selected `XNEW/XCNEW` allocations.

Reservation sets are bit vectors of `set_el_t`. `els_in_cycle_reserv` sizes one cycle by unit count, `els_in_reservs` sizes the full window by `max_cycles_num`, and `units_array` maps unit numbers back to declarations. Exclusion and presence/absence constraints are converted to bitset/pattern tables keyed by unit number.

Timing and progress state is tracked through `ticker_t` globals for checking, transformation, NDFA creation, DFA conversion, minimization, equivalence-class construction, generation, output, and total runtime.

## Dependencies

This chunk depends on GCC generator infrastructure headers and utilities: `bconfig.h`, `system.h`, `coretypes.h`, `tm.h`, `rtl.h`, `obstack.h`, `errors.h`, `gensupport.h`, GCC `vec`/`auto_vec`, `htab`, allocation macros such as `XNEWVEC` and `XOBNEWVEC`, diagnostics such as `error`, `warning`, `fatal`, and `fatal_at`, RTL accessors and types, `fnmatch`, and run-time helpers like `get_run_time`.

The parser entry points depend on RTL record layouts from `rtl.def`: field positions for CPU units, bypasses, reservations, automata, and insn reservations are hard-coded through `XSTR`, `XINT`, and `XEXP`.

The generated-code output assumes scheduler-side GCC APIs and names exist outside this generator, including `rtx`, `rtx_insn`, `INSN_UID`, `as_a<rtx_insn *>`, `const0_rtx`, `gcc_checking_assert`, `ATTRIBUTE_UNUSED`, `ARG_UNUSED`, `XRESIZEVEC`, and generated attribute function `internal_dfa_insn_code`.

The chunk also references later-in-file orchestration not included in the range. Functions such as `expand_automata`, `write_automata`, `generate`, `output_statistics`, `output_description`, and the remainder of latency emission are declared by context or visible in symbol scans but are outside this line range.

## Risks And Edge Cases

The code relies heavily on phase ordering. For example, regexp nodes are parsed as `rm_unit` first and only later converted to `rm_reserv`; state bitset sizing is valid only after `evaluate_max_reserv_cycles`; table output assumes states have already been enumerated and insn equivalence classes assigned. Calling helpers out of phase can produce invalid assertions, wrong generated tables, or stale global data.

Several helpers use temporary global storage. `reserv_str` drives parser diagnostics, `temp_reserv` is reused by conflict checks, `excl_set` is reused by `get_excl_set`, `current_automata_list` is consumed by `automata_list_finish`, and `output_states_vect` is shared across output routines. These functions are not reentrant and are sensitive to nested calls that mutate the same globals.

The reservation parser is simple and custom. It accepts whitespace-stripped tokens, tracks parentheses only when requested, and uses `atoi` for repeat counts. Invalid or surprising strings are reported with generator diagnostics, but complex malformed inputs can rely on follow-up validation rather than a standalone grammar.

`string_hash` advances the pointer in the loop condition and then hashes `*string`, so it appears to skip the first character and include the terminating byte instead of the tested byte. Correctness is preserved by equality checks in the hash tables, but collision behavior may be worse than intended.

The unit-to-automata distribution checker contains an `if (alt < n_alts && 0)` block that disables diagnostic emission. The surrounding analysis still runs for multi-automaton descriptions, but visible error reporting for that specific rule is compiled out in this chunk.

State explosion is an inherent risk. The implementation mitigates it with `form_reservs_matter`, same-reservation instruction representatives, optional DFA minimization, comb vectors, and progress output, but NDFA/DFA construction still explores reachable reservation states and can be expensive for broad alternatives or long reservation windows.

`output_dead_lock_vect` returns early when no locked states are found before releasing `output_states_vect` and `dead_lock_vect`; vector storage cleanup is therefore skipped on that path. This is in generator code and likely bounded by process lifetime, but it is a visible resource-management edge case.

Line 8389 cuts off `output_internal_insn_latency_func` in the middle of generating a nested switch for bypass latency cases. Any analysis of emitted latency semantics is incomplete without the following chunk.

## Unresolved Cross-Chunk References

The top-level public driver flow is outside this chunk. The file-level comments say `expand_automata` and `write_automata` are the major exported phases, but their definitions and the generator `main` are after line 8389.

The remainder of `output_internal_insn_latency_func` is not visible. The code after this boundary must be read to resolve how bypass guards are emitted, how default latencies are used, how maximal latency differs from normal latency, and how final `insn_latency` wrappers are generated.

Description-file and statistics output are outside this chunk. Visible helpers create regexp and state/table representations, but `output_description`, `output_automaton_descriptions`, `output_statistics`, and time-statistics emission are not covered by the requested range.

Automata lifecycle cleanup and initialization beyond the local abstract-data initializers are only partly visible. Later orchestration determines when `irp`, hash tables, vectors, output files, generated pseudo declarations, and caches are initialized or released.



### chunk_5f4d2e8c28bd_0002 lines 8390-9687

# Chunk Research: chunk_5f4d2e8c28bd_0002

Source path: `sources/gcc/gcc/genautomata.cc`  
Line range: 8390-9687

## Scope And Role

This chunk is the closing portion of `genautomata.cc`, the GCC generator that reads machine-description automata declarations and emits generated C/C++ support code for pipeline hazard recognition. The chunk begins in the middle of generated latency-function emission, then covers:

- Emission of public scheduler/PHR interface helpers such as `insn_latency`, `maximal_insn_latency`, `print_reservation`, CPU-unit query helpers, DFA cache lifecycle helpers, and instruction-reservation predicates.
- Optional verbose `.dfa` description output for the parsed reservations and generated automata.
- Statistics and timing output for automata generation.
- Top-level generation orchestration, including description checking, automata construction, important-automata marking, generated-code output, cleanup, and `main`.

The visible code is mostly generator control and `fprintf`-based code emission. Its output depends heavily on global IR and automaton state built in earlier chunks.

## APIs And Generated Interfaces

Visible generator functions that emit target-facing generated APIs:

- `output_internal_maximal_insn_latency_func()` emits static `internal_maximal_insn_latency(int internal_insn_code)`, returning the maximum of an instruction reservation's default latency and all bypass latencies when bypasses exist, or `default_latencies[internal_insn_code]` otherwise.
- `output_insn_latency_func()` emits public `INSN_LATENCY_FUNC_NAME(rtx_insn *, rtx_insn *)`. It evaluates both RTL instructions into internal DFA instruction codes, then calls `INTERNAL_INSN_LATENCY_FUNC_NAME`.
- `output_maximal_insn_latency_func()` emits public `maximal_insn_latency(rtx_insn *)`, evaluates one RTL instruction code, then calls generated `internal_maximal_insn_latency`.
- `output_print_reservation_func()` emits `PRINT_RESERVATION_FUNC_NAME(FILE *, rtx_insn *)`, building a generated `reservation_names[]` table from reservation regexps and printing the selected entry or `NOTHING_NAME`.
- `output_get_cpu_unit_code_func()` emits `GET_CPU_UNIT_CODE_FUNC_NAME(const char *)`, with a sorted static name/code table and generated binary search over query CPU units.
- `output_cpu_unit_reservation_p()` emits `CPU_UNIT_RESERVATION_P_FUNC_NAME(STATE_TYPE_NAME, int)`, checking per-automaton reserved-unit bit tables for a queried CPU unit code.
- `output_insn_has_dfa_reservation_p()` emits `INSN_HAS_DFA_RESERVATION_P_FUNC_NAME(rtx_insn *)`, returning whether the instruction maps to a non-advance-cycle DFA reservation.
- `output_dfa_clean_insn_cache_func()` emits both `DFA_CLEAN_INSN_CACHE_FUNC_NAME()` and `DFA_CLEAR_SINGLE_INSN_CACHE_FUNC_NAME(rtx_insn *)` for invalidating generated instruction-code caches.
- `output_dfa_start_func()` emits `DFA_START_FUNC_NAME()`, allocating the generated `DFA_INSN_CODES_VARIABLE_NAME` cache using `get_max_uid()` and initializing it to `-1`.
- `output_dfa_finish_func()` emits `DFA_FINISH_FUNC_NAME()`, freeing the cache.

Visible diagnostic/description APIs:

- `output_regexp()`, `output_unit_set_el_list()`, `output_pattern_set_el_list()`, `output_description()`, `output_automaton_name()`, `output_automaton_units()`, `output_state_arcs()`, `output_state()`, and `output_automaton_descriptions()` write a readable `.dfa` file when `v_flag` is enabled.
- `output_statistics(FILE *)` writes automaton counts, locked-state counts, and in non-`NDEBUG` builds table-size/debug allocation totals.
- `output_time_statistics(FILE *)` writes timed phase summaries.

Top-level APIs:

- `parse_automata_opt(const char *)` is passed to `init_rtx_reader_args_cb` and recognizes generator options, mutating global flags.
- `initiate_automaton_gen(const char **argv)` initializes global tables, IR storage, output streams, and the default `.dfa` output filename.
- `expand_automata()` converts collected declarations into the `description` object, validates and transforms the description, builds automata, checks issuability, and computes important automata per instruction.
- `write_automata()` emits generated code, optional verbose descriptions/statistics/timing, then releases generator state.
- `main()` reads machine-description RTL entries, dispatches them to `gen_*` declaration builders, invokes expansion and output, and returns GCC generator success/failure status.

## Control Flow

Latency emission at the chunk start completes a generated nested switch over output instruction and input instruction reservation numbers. Bypass entries for the same input reservation are grouped by walking `bypass->next` inside an inner loop; guarded bypasses emit runtime `if (guard(insn, insn2)) return latency;`, unguarded entries return immediately.

`write_automata()` is the primary output pipeline:

1. Start `output_time`, optionally report progress to `stderr`.
2. Emit generated automata tables and generated state/chip definitions.
3. Emit generated transition, delay, reset, deadlock, latency, print-reservation, CPU-unit query, reservation predicate, cache, start, and finish functions.
4. If verbose mode is enabled, open the `.dfa` description file, output the original description and generated automata descriptions, then append statistics.
5. If stats or timing modes are enabled, print statistics/timing to `stderr`.
6. Finish states, arcs, automata lists, declaration tables, and the obstack; remove the `.dfa` file if errors occurred after it was opened.

`expand_automata()` is the primary generation pipeline before output:

1. Allocate `description` with room for collected declaration pointers plus special entries.
2. Copy `decls` into `description->decls` and assign dense `query_num` values to query CPU units.
3. Run `check_all_description()`.
4. If no errors, transform instruction regexps and check automaton/unit distributions.
5. If still clean, call `generate()` and then `check_automata_insn_issues()`.
6. If still clean, call `form_important_insn_automata_lists()`.

`generate()` initializes automata-related subsystems and calls `create_automata()`. It caps `automata_num` to `description->units_num`, though `parse_automata_opt()` still treats `-split` as unimplemented.

`main()` establishes the end-to-end flow:

1. Initialize option parsing and RTL reader with `parse_automata_opt`.
2. Initialize generator storage and declaration tables.
3. Read all MD RTL definitions and dispatch recognized automata forms to `gen_cpu_unit`, `gen_query_cpu_unit`, `gen_bypass`, set builders, automaton builders, reservation builders, and instruction-reservation builders.
4. Abort early on accumulated errors.
5. If declarations exist, expand automata, emit generated include prologue, and call `write_automata()`.
6. If no declarations exist, emit a small non-empty translation unit.
7. Flush `stdout` and return `FATAL_EXIT_CODE` on output error or accumulated generator errors.

## State

Important global state read or mutated in this chunk:

- `description`: allocated and populated in `expand_automata()`, then used by nearly every output/statistics helper for declaration counts, instruction counts, query-unit counts, and automaton lists.
- `decls`: the pre-description vector populated by the `gen_*` functions in `main()`.
- `units_array`: copied and sorted by `output_get_cpu_unit_code_func()` when emitting the generated CPU-unit lookup table.
- `state_reservs`: a temporary `vec<reserv_sets_t>` used by `output_state()` to flatten component states into reservation sets, sort them, remove duplicates, and print the readable state body.
- `automaton_states`: a temporary `vec<state_t>` used by `form_important_insn_automata_lists()` to collect all passable states before scanning arcs.
- Timing tickers: `all_time`, `check_time`, `generation_time`, `automaton_generation_time`, and `output_time`.
- Option flags: `no_minimization_flag`, `time_flag`, `stats_flag`, `v_flag`, `w_flag`, `ndfa_flag`, `collapse_flag`, and `progress_flag`.
- Error state: `have_error` gates transformation, generation, output, and process exit.
- Output handles: `output_file` is set to `stdout`; `output_description_file` is opened only in verbose mode; `output_description_file_name` is built in the obstack.

Generated state emitted into the output file:

- `static int *DFA_INSN_CODES_VARIABLE_NAME;`
- `static int DFA_INSN_CODES_LENGTH_VARIABLE_NAME;`
- Generated static reservation-name and CPU-unit name/code tables.
- Generated cache initialization/cleanup functions that assume the cache length is based on `get_max_uid()`.

`form_important_insn_automata_lists()` mutates per-`ainsn` `important_p` flags and per-instruction-reservation `important_automata_list` fields. It marks an instruction important when any outgoing arc using that instruction changes state (`arc->to_state != s`), then records automata where an important `ainsn` corresponds to each `dm_insn_reserv` declaration.

## Dependencies

This chunk depends on data structures and helpers defined earlier in the file:

- Declaration and IR types/macros such as `decl_t`, `unit_decl_t`, `automaton_t`, `state_t`, `arc_t`, `ainsn_t`, `regexp_t`, `DECL_*`, `dm_*`, and special declarations such as `advance_cycle_insn_decl`.
- Output naming macros such as `INSN_LATENCY_FUNC_NAME`, `DFA_INSN_CODE_FUNC_NAME`, `STATE_TYPE_NAME`, `CHIP_NAME`, `CPU_UNITS_QUERY_MACRO_NAME`, and many generated parameter-name macros.
- Automata construction and traversal helpers such as `initiate_states`, `create_automata`, `pass_states`, `first_out_arc`, `next_out_arc`, `output_tables`, `output_chip_definitions`, and `finish_*`.
- Reservation formatting and comparison helpers such as `regexp_representation`, `finish_regexp_representation`, `output_reserv_sets`, `reserv_sets_cmp`, and `comb_vect_p`.
- Error/reporting and utility APIs from GCC generator infrastructure, including `fatal`, `error`, `warning`, `perror`, `xstrerror`, `init_rtx_reader_args_cb`, `read_md_rtx`, `print_rtl`, `print_active_time`, obstacks, `vec`, `XNEWVEC`, and `XCREATENODEVAR`.
- MD RTL codes consumed in `main()`: `DEFINE_CPU_UNIT`, `DEFINE_QUERY_CPU_UNIT`, `DEFINE_BYPASS`, `EXCLUSION_SET`, `PRESENCE_SET`, `FINAL_PRESENCE_SET`, `ABSENCE_SET`, `FINAL_ABSENCE_SET`, `DEFINE_AUTOMATON`, `AUTOMATA_OPTION`, `DEFINE_RESERVATION`, and `DEFINE_INSN_RESERVATION`.

The generated output also depends on target-side GCC headers printed by `main()` before `write_automata()`, including `config.h`, `system.h`, `rtl.h`, `recog.h`, `insn-attr.h`, `diagnostic-core.h`, `function.h`, and `emit-rtl.h`.

## Risks And Edge Cases

- The line range starts inside `output_internal_insn_latency_func()`, so the full generated latency-switch setup and default-latency table contract are outside this chunk.
- `output_internal_maximal_insn_latency_func()` only emits special switch cases for instruction reservations with bypass lists. Instructions without bypasses fall through to `default_latencies[]`; this relies on default latency tables being complete and internal instruction codes being bounded elsewhere.
- Bypass emission groups consecutive bypass entries with the same `in_insn_reserv`. Correct behavior depends on earlier sorting/ordering of `bypass_list`; an unguarded bypass asserts that no later entry has the same input reservation.
- `output_print_reservation_func()` indexes `reservation_names[internal_code]` after clamping values above `ADVANCE_CYCLE_VALUE_NAME`, and asserts declaration numbering matches table order. Mismatched `insn_num` assignment or `collapse_flag` accounting can corrupt printed names.
- `output_get_cpu_unit_code_func()` sorts all units but emits only `query_p` units. Binary search remains correct because filtering preserves sorted order, but duplicate names or bad `query_num` assignment would make lookup ambiguous.
- `output_cpu_unit_reservation_p()` emits a generated `gcc_assert` for CPU code bounds. In assertion-disabled generated builds, out-of-range codes can index reserved-unit bit tables unless callers validate.
- `output_dfa_clear_single_insn_cache_func()` checks only `INSN_UID(insn) < length`; a negative UID would index before the cache if such a value can reach this generated function.
- `remove_state_duplicate_reservs()` assumes `state_reservs` is non-empty. `output_state()` always calls `add_state_reservs(state)` first, so empty states would require unexpected upstream state shape.
- `base_file_name()` initializes `directory_name_length` to `strlen(file_name)` and probes the terminating NUL first. This is intentional enough to work, but it depends on decrementing before returning the base pointer and deserves care if rewritten.
- `parse_automata_opt()` recognizes `-split` but immediately calls `fatal`, while `generate()` still reads `split_argument`. Any future implementation must reconcile option parsing, argument consumption, and `automata_num` selection.
- In `write_automata()`, after flushing `output_description_file`, the code checks `ferror(stdout)` rather than `ferror(output_description_file)`. If this is not handled elsewhere, write errors on the verbose `.dfa` stream may be missed.
- `write_automata()` frees declaration tables and the obstack after output. Any emitted-output routine called after this point would be use-after-free; current control flow avoids that.
- `main()` assumes `argv[1]` is available after successful `init_rtx_reader_args_cb()`. That reader callback must enforce required input arguments.

## Unresolved Cross-Chunk References

- The beginning of `output_internal_insn_latency_func()` and the definitions of `output_default_latencies()` and `output_internal_insn_code_evaluation()` are outside this chunk.
- Declaration construction functions called from `main()` (`gen_cpu_unit`, `gen_bypass`, `gen_reserv`, `gen_insn_reserv`, and set/automaton builders) are outside this chunk, so the exact population rules for `decls`, `units_array`, bypass ordering, and instruction numbering are unresolved here.
- Automata generation internals (`create_automata`, NDFA/DFA conversion, minimization, transition table compression, locked-state calculation, and equivalence-class creation) are only invoked or reported here.
- The table-output functions called by `write_automata()` are defined earlier, including transition/min-delay/deadlock/reset implementations and generated chip layout.
- Cleanup helpers `finish_states`, `finish_arcs`, `finish_automata_lists`, and declaration-table finishers are outside this chunk, so this report cannot verify full ownership/lifetime guarantees.
- Generated consumer expectations for emitted functions live outside this file in GCC scheduler and target code; this chunk exposes names and signatures but not all call sites.

