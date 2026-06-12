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

