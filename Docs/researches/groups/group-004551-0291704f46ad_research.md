## `sources/bpf-next/tools/perf/util/dwarf-aux.c`
Libdw helper layer for perf’s DWARF consumers: CU/file lookup (`cu_find_realpath`, `cu_find_lineinfo`), DIE tree traversal (`die_find_child`, `cu_walk_functions_at`, `die_walk_lines`, `die_walk_instances`), type/member/variable resolution (`die_get_real_type`, `die_find_variable_by_reg/addr`, `die_collect_*`), CFA/prologue helpers, and type-name formatting via `strbuf`; it depends on elfutils `libdw`, perf debug logging, string helpers, and DWARF register conventions.  
Integration/risk: this is the main bridge from raw DWARF DIE/location data to probe/annotation logic, but it intentionally supports only simple location expressions (`check_allowed_ops`), recursively walks trees/scopes, and has edge-sensitive code paths such as `cu_getsrc_die`’s pre-decrement search and filename recovery via `DW_AT_decl_file`, so malformed or unusual debug info can degrade to `-ENOENT`/`-EINVAL` or worse.

## `sources/bpf-next/tools/perf/util/dwarf-aux.h`
Public contract for the DWARF helper layer: it exposes CU/DIE lookup APIs, type and variable resolution, inline/function walkers, `line_walk_callback_t`, callback return semantics for `die_find_child`, `struct die_var_type`, and frame/CFA lookup; it includes elfutils DWARF headers directly, so callers are coupled to libdw types.  
Study notes/risk: the header mixes stable public helpers with semi-internal ones like `__die_get_real_type`, and some ownership/lifetime rules are only implicit from implementation comments (for example lists/scopes allocated by helper functions), so consumers need the `.c` file for correct memory and error-handling expectations.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-arm.c`
Minimal ARM mapping shim: `__get_dwarf_regnum_for_perf_regnum_arm` validates `perf_regnum` against `PERF_REG_ARM_MAX` and returns it unchanged, implying perf and DWARF numbering are treated as identical for this architecture.  
Integration/risk: it is pure translation glue used by generic register/DWARF code; any divergence between kernel `perf_regs.h` numbering and DWARF numbering would break silently because there is no translation table or feature gating beyond the bounds check.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-arm64.c`
ARM64 equivalent of the ARM shim: `__get_dwarf_regnum_for_perf_regnum_arm64` only range-checks against `PERF_REG_ARM64_MAX` and otherwise returns the same register number.  
Integration/risk: this keeps the fast path trivial, but it encodes a strong ABI assumption that perf register numbering stays identical to DWARF numbering across toolchain/kernel changes.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-csky.c`
C-SKY has real architecture-specific logic: ABI-v1/v2 DWARF register-name tables (`csky_dwarf_regs_table_abiv1/abiv2`), reverse lookup by name (`__get_csky_regnum`), string lookup by DWARF index (`__get_csky_regstr`), and perf-reg to DWARF-reg translation keyed by `EF_CSKY_ABIV2`; it depends on the C-SKY ELF flags and UAPI perf register definitions.  
Risk/study notes: many mappings are intentionally missing (`TODO` entries), the perf-reg translator uses `0` as both a valid DWARF register and an invalid sentinel, and its bounds check uses `>` instead of `>=`, so valid zero-mapped registers and the last out-of-range index are both fragile spots.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-loongarch.c`
LoongArch uses the same model as ARM/ARM64: `__get_dwarf_regnum_for_perf_regnum_loongarch` just checks `PERF_REG_LOONGARCH_MAX` and returns the perf register number as the DWARF number.  
Integration/risk: it is low-complexity translation glue, but it assumes long-term identity between kernel perf numbering and DWARF numbering.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-mips.c`
MIPS is mostly identity-mapped except for PC: `__get_dwarf_regnum_for_perf_regnum_mips` remaps `PERF_REG_MIPS_PC` to DWARF register `37`, then returns the raw perf register number for all other in-range registers.  
Integration/risk: the special-case highlights that MIPS numbering is not fully identity-based; if additional MIPS perf registers diverge from DWARF, this implementation will lag because only PC is translated explicitly.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-powerpc.c`
PowerPC combines instruction decoding and register translation: helper macros extract D/DS/X-form fields, `get_powerpc_regs` populates `annotated_op_loc` for source/target/offset analysis, and `__get_dwarf_regnum_for_perf_regnum_powerpc` maps selected perf regs to DWARF numbers via a sparse table.  
Risk/study notes: several perf registers remain unimplemented, X-form offset handling is explicitly missing, and the sparse-table translator uses `0` as a sentinel with only a partial special-case for reg 0 plus a `>` rather than `>=` bounds check, so edge-index handling is brittle.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-riscv.c`
RISC-V again uses the trivial mapping form: `__get_dwarf_regnum_for_perf_regnum_riscv` range-checks against `PERF_REG_RISCV_MAX` and returns the same number.  
Integration/risk: useful as a baseline, but it hard-codes the assumption that perf and DWARF register spaces remain aligned.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-s390.c`
s390 uses a sparse translation table because perf and DWARF numbering differ for FP/mask/PC registers; `__get_dwarf_regnum_for_perf_regnum_s390` special-cases perf reg 0 and otherwise maps through `dwarf_s390_regnums`.  
Risk/study notes: the table is straightforward but uses zero as “unmapped” for every non-special-cased entry and also checks `perf_regnum > ARRAY_SIZE(...)` instead of `>=`, so the top invalid index is an obvious edge case.

## `sources/bpf-next/tools/perf/util/dwarf-regs-arch/dwarf-regs-x86.c`
x86 holds both textual and perf-reg mappings: `i386_regidx_table`/`x86_64_regidx_table` translate `%reg` names to DWARF numbers, `get_regnum` enforces a leading `%`, and the `__get_dwarf_regnum_for_perf_regnum_*` tables map perf sample register slots to DWARF indices; it also uses `DWARF_REG_PC` for textual `ip/rip/eip`.  
Risk/study notes: the x86-64 name table contains a suspicious `{"edx", 3}` entry in the RBX group, the perf-reg tables share the same `0`-as-sentinel and `>` vs `>=` edge behavior as other sparse mappers, and textual PC handling is intentionally distinct from the regular DWARF register index tables.

## `sources/bpf-next/tools/perf/util/dwarf-regs.c`
Generic dispatcher for DWARF register naming/lookup: `get_dwarf_regstr`, `get_dwarf_regnum`, and `get_dwarf_regnum_for_perf_regnum` fan out on ELF `e_machine` and sometimes `e_flags`, using arch-provided register tables plus per-arch helpers, while `get_libdw_frame_nregs` caps lookups to what libdw frame code supports.  
Risk/study notes: `get_dwarf_regnum` duplicates and trims `regname` but accidentally passes the original `name` into the arch-specific backends, so the normalization step is effectively unused, and support coverage is asymmetric across `get_dwarf_regstr`, textual lookup, and perf-reg lookup.

## `sources/bpf-next/tools/perf/util/env.c`
Implements `struct perf_env` lifecycle and lazy population: BPF/BTF RB-tree insertion/lookup under rwsems, teardown via `perf_env__exit`, lazy reads for arch/CPUID/PMU mappings/topology, PMU capability capture, NUMA lookup caching, and helper predicates such as `perf_env__kernel_is_64_bit` and x86 vendor checks.  
Integration/risk: this is the runtime environment cache shared across perf tools, but there are several sharp edges visible here: `perf_env__set_cmdline` stores argument pointers rather than deep-copying contents despite the comment, x86 vendor detection caches globally in static variables across env instances, and `perf_env__find_br_cntr_info` assumes PMU capability storage exists before dereferencing it.

## `sources/bpf-next/tools/perf/util/env.h`
Data model for perf runtime environment: topology (`cpu_topology_map`, NUMA, memory, hybrid nodes, caches, domains), PMU capability storage, BPF/BTF trees under `HAVE_LIBBPF_SUPPORT`, cgroup tree, time-conversion state, and the exported APIs for init/read/lookup/free operations.  
Study notes/risk: this header is central to many perf subsystems because it carries both host metadata and session-derived metadata, so fields such as `e_machine`, `e_flags`, `pmu_caps`, and the optional BPF trees are ABI-relevant within perf’s own codebase and need initialization/teardown discipline.

## `sources/bpf-next/tools/perf/util/event.c`
Core perf-event formatting and processing helpers: `perf_event__name`, many `perf_event__fprintf_*` printers, thin `perf_event__process_*` wrappers into `machine__process_*`, kallsyms symbol-start lookups, schedstat printers, and address-to-map/symbol resolution through `thread__find_map*`, `thread__find_symbol*`, and `machine__resolve`.  
Integration/risk: this file sits on the hot path between raw `union perf_event` records and higher-level machine/thread/symbol state, with heavy dependence on globals like `perf_host`, `perf_guest`, and `symbol_conf`; the code is robustly layered, but incorrect cpumode/sample metadata or missing maps turn quickly into filtered or unresolved samples.

## `sources/bpf-next/tools/perf/util/event.h`
Public event-side definitions for perf user space: sample mask constants, `PRI_l*64` compatibility macros, callchain and branch flag definitions, synthesized-event IDs and raw payload structs, helper macros for raw-data alignment, event-processing/printing prototypes, and guest/cpumode inline helpers.  
Study notes/risk: the synthesized-event structs are ABI-shaped around 8-byte aligned `PERF_SAMPLE_RAW` payloads with an explicit 4-byte padding convention, and helpers like `perf_synth__raw_data(void *p) { return p + 4; }` rely on GNU-style `void *` arithmetic rather than strict standard C.

## `sources/bpf-next/tools/perf/util/events_stats.h`
Header-only accounting model for event ingestion: `struct events_stats` separates lost events, lost samples, BPF-dropped samples, AUX losses/collisions, unknown IDs, and auxtrace errors, while `struct hists_stats` tracks total periods, latency, and filtered/non-filtered sample counts.  
Study notes/risk: the long comment is the key semantic guide here because it explains why superficially similar counters differ, and the fixed-size arrays depend directly on perf record and auxtrace enum ranges, so ABI growth on those enums requires recompilation.

## `sources/bpf-next/tools/perf/util/evlist.c`
Large control plane for event lists: creation/init/destruction, event insertion and grouping, ID-position derivation, CPU/thread map creation, mmap setup, workload fork/cork logic, enable/disable paths, sample parsing, pollfd/control-fd management, delayed enable timers, name uniquification, branch-counter bookkeeping, and assorted validation helpers.  
Integration/risk: this is one of perf’s main orchestration modules and touches PMUs, mmap transport, BPF filters, tracing, threading, and workload launch, so the main study areas are iterator semantics (`evlist_cpu_iterator` with optional affinity), control protocol parsing (`enable/disable/snapshot/evlist/stop/ping`), and edge behavior around grouped events, dummy events, and backward ring-buffer state transitions.

## `sources/bpf-next/tools/perf/util/evlist.h`
Public API and state for `struct evlist`: wraps `struct perf_evlist` with perf-tool-specific state such as enable flags, ID positions, backward-mmap state machine, workload/process-control fds, stats, selected event, event-enable timer, metric-event tree, and deferred samples; it also defines the iterator macros, control-command strings, and many lifecycle/configuration entry points.  
Study notes/risk: the header is effectively the contract for most perf record/stat/report event-list operations, and the documented `bkw_mmap_state` transitions plus the CPU-iterator semantics are especially important because later code assumes callers preserve those invariants.
