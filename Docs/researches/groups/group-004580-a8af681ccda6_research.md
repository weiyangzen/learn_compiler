## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_distill.c`
Purpose: exercises libbpf’s base/split BTF distillation and relocation logic, including anonymous type handling, duplicate-name disambiguation, missing-type failures, endianness propagation, and embedded-type size checks.

Important symbols/configuration: `test_distilled_base()` is the main coverage case; `btf__distill_base()` produces `btf3`/`btf4`; `btf__relocate()` rebinds distilled split BTF back to a full base. The `VALIDATE_RAW_BTF` blocks are the real specification: named composite/enum base types become empty shells in distilled base, anonymous ones are copied into split BTF in full.

Dependencies/integration: relies on libbpf BTF constructors/parsers plus selftest assertion macros from `test_progs.h` and `btf_helpers.h`. `test_btf_distill()` registers subtests for the selftests harness.

Risks: this test is tightly coupled to exact type ID remapping and textual raw-BTF dumps, so benign libbpf serialization changes can break it. Negative cases depend on `-EINVAL`, so error contract changes would also ripple here.

Study notes: this file is a good map of intended `btf__distill_base()` semantics: reference closure over split types, anonymous type duplication into split output, ambiguity-by-name/size rules, and relocation failure modes when target base BTF cannot uniquely satisfy a distilled placeholder.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_dump.c`
Purpose: validates BTF-to-C dumping and BTF type-data pretty-printing across many type classes, formatting modes, incremental state, strings, datasecs, type tags, and kernel-derived BTF.

Important symbols/configuration: `btf_dump_all_types()`, `test_btf_dump_case()`, `test_ctx`, `test_ctx__dump_and_compare()`, and the `TEST_BTF_DUMP_*` macro family drive most checks. `btf_dump_test_cases[]` maps fixture objects to expected source snippets embedded in their `.c` files. Flags under test include `BTF_F_COMPACT`, `BTF_F_NONAME`, `BTF_F_ZERO`, and `emit_strings`.

Dependencies/integration: uses libbpf dump APIs (`btf_dump__new`, `btf_dump__dump_type`, `btf_dump__dump_type_data`), kernel BTF via `libbpf_find_kernel_btf()`, ELF/object fixtures, and shell tools (`awk`, `diff`) for golden-output comparison. `test_btf_dump()` is the selftest entry.

Risks: output expectations are intentionally exact, so formatting changes in libbpf can cause broad failures. Some tests depend on host/compiler details (`__int128` naming variants, libc `open_memstream`, kernel BTF contents). The `system(diff_cmd)` path also assumes shell/tool availability.

Study notes: this is the central executable spec for libbpf’s dump layer. The incremental test is particularly useful because it verifies dumper state reuse and name conflict resolution, not just one-shot rendering.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_endian.c`
Purpose: verifies BTF raw serialization/deserialization across endianness changes, including reopening swapped raw data and appending new types after endian flips.

Important symbols/configuration: `test_btf_endian()` derives host endianness at compile time, flips via `btf__set_endianness()`, compares raw blobs from `btf__raw_data()`, checks swapped `btf_header.magic`, then adds a `VAR` and ensures reparsed swapped BTF exposes native logical fields.

Dependencies/integration: depends on libbpf BTF raw APIs and selftests assertions. Uses `btf_dump_test_case_syntax.bpf.o` as fixture input.

Risks: assumes endianness toggling is lossless and that raw-data identity across reparsing holds exactly. Coverage is focused on header/type decoding, not broader semantic equivalence for all kinds.

Study notes: the last phase matters most: it shows that non-native raw storage must still decode to sane in-memory `struct btf_type` accessors after mutation.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_field_iter.c`
Purpose: tests internal BTF field iteration helpers over every supported kind shape represented here: names/strings and referenced type IDs.

Important symbols/configuration: global `fields[]` is the oracle, indexed by BTF type ID. `btf_field_iter_init(..., BTF_FIELD_ITER_STRS/IDS)` and `btf_field_iter_next()` are exercised for ints, pointers, arrays, structs/unions, enums, typedef/qualifiers, funcs, vars, tags, enum64, and datasec.

Dependencies/integration: uses libbpf public BTF builders plus internal iterator API from `bpf/libbpf_internal.h`. `VALIDATE_RAW_BTF` fixes the constructed layout before iteration assertions.

Risks: this test depends on internal iterator semantics and exact iteration order, so refactors in libbpf internals could break it without external ABI changes. `fields[]` is brittle because it is manually aligned with fabricated type IDs.

Study notes: useful for understanding what “fields” mean per kind: strings cover names/value names, IDs cover referenced type IDs or datasec var-info type IDs.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_kind.c`
Purpose: validates new BTF kind-layout metadata encoding in headers and permissive decoding of previously unrecognized kinds when layout descriptors are present.

Important symbols/configuration: `test_btf_kind_encoding()` checks `btf_header.layout_off/layout_len` when `btf_new_opts.add_layout` is toggled. `test_btf_kind_decoding()` hand-edits raw BTF, injects an extra `btf_layout` entry for `NR_BTF_KINDS`, rewrites a typedef’s `info` kind field, and verifies parsing behavior under different `info_sz`/`elem_sz` settings.

Dependencies/integration: relies on libbpf raw BTF layout support, direct header/type mutation, and temp-file reparse via `btf__parse_raw()`.

Risks: this is very serialization-format sensitive and assumes exact internal placement of the target typedef within the raw type section. Any change to empty-BTF layout, `NR_BTF_KINDS`, or raw packing can invalidate offsets.

Study notes: the core design being tested is forward-compatible parsing through explicit per-kind layout descriptors, including skipping opaque per-type payloads.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_map_in_map.c`
Purpose: tests BTF-described map-in-map behavior for lookup/update routing and inner-map compatibility checks.

Important symbols/configuration: `test_lookup_update()` loads `test_btf_map_in_map.skel.h`, swaps different inner map FDs into several outer maps, mutates `skel->bss->input`, then verifies expected values landed in selected inner maps. `test_diff_size()` checks which outer maps reject incompatible inner sizes.

Dependencies/integration: depends on the generated skeleton and kernel map-in-map support. `bpf_map_id()` inspects map metadata with `bpf_map_get_info_by_fd()`.

Risks: uses `usleep(1)` as a synchronization nudge after writing BSS inputs, so timing assumptions are implicit. Test semantics depend heavily on the unseen BPF side.

Study notes: visible C side mainly validates control-plane map replacement and compatibility; actual data-path behavior lives in the skeleton program.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_module.c`
Purpose: minimal smoke test for loading module BTF on top of vmlinux BTF and resolving a known symbol.

Important symbols/configuration: `module_name = "bpf_testmod"` and `symbol_name = "bpf_testmod_test_read"` are the fixed fixtures. `env.has_testmod` gates the test.

Dependencies/integration: uses `btf__load_vmlinux_btf()` and `btf__load_module_btf()`. Tied to the test kernel module environment.

Risks: almost entirely environment-sensitive; failure may indicate missing module/test setup rather than libbpf regression.

Study notes: good reference for the minimum sequence to obtain module BTF with vmlinux as base.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_permute.c`
Purpose: validates `btf__permute()` for both base and split BTFs, including success cases and invalid mappings.

Important symbols/configuration: `permute_base_check()` and `permute_split_check()` encode expected post-permutation layouts. `test_permute_base()` permutes a 6-type base BTF with a full ID map including index 0. `test_permute_split()` permutes only split-local IDs, using `start_id = btf__type_cnt(base_btf)`.

Dependencies/integration: pure libbpf BTF constructor/manipulation test via `btf_helpers.h`.

Risks: exact type-ID and serialization assertions make this brittle to implementation changes. Negative cases codify API rules: no remapping of ID 0 in split context, map size must match scope, no duplicate targets, no mapping into base-ID space from split.

Study notes: this file is the clearest statement of the permutation API contract for split BTFs.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_sanitize.c`
Purpose: tests feature-gated sanitization that strips unsupported BTF layout metadata before object load.

Important symbols/configuration: custom raw `layout_btf` embeds a header, one `INT`, and two `btf_layout` entries. `test_btf_sanitize_layout()` fabricates a feature cache with `FEAT_BTF_LAYOUT = FEAT_MISSING`, installs it into `skel->obj`, then calls `bpf_object__sanitize_btf()` and checks that `layout_off/layout_len` are zeroed and string offsets compacted.

Dependencies/integration: uses libbpf internal feature-cache APIs from `bpf/libbpf_internal.h`, the `kfree_skb` skeleton only as a convenient `bpf_object`, and raw BTF creation/parsing.

Risks: depends on internal feature plumbing and sanitizer behavior, not just public API. The handcrafted raw layout must stay consistent with `struct btf_header` semantics.

Study notes: this is about loader-side adaptation to kernel capabilities, not kernel BTF behavior itself.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_skc_cls_ingress.c`
Purpose: integration test for a TC ingress BPF program that inspects socket/request-socket state and syncookie generation across IPv4, IPv6, and dual-stack cases.

Important symbols/configuration: `prepare_netns()` creates a `clsact` ingress hook on loopback, enables specific TCP sysctls, and attaches `skel->progs.cls_ingress`. `run_test()` switches syncookie mode via `/proc/sys/net/ipv4/tcp_syncookies`, opens a listener, connects/accepts, and asserts BSS-observed fields like `listen_tp_sport`, `req_sk_sport`, `gen_cookie`, `recv_cookie`, and `mss`.

Dependencies/integration: depends on network namespace helpers, tc hook APIs, the generated skeleton, and sysctl access. The `tests[]` table enumerates the six scenarios.

Risks: heavily environment- and kernel-behavior-sensitive; loopback stack, syncookie config, and socket behavior must match expectations. Failures may stem from infrastructure, not logic.

Study notes: the C harness documents expected observable differences between request-socket handling with syncookies enabled versus disabled.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_split.c`
Purpose: tests creation, dumping, raw serialization, and reparsing of split and multi-split BTF hierarchies.

Important symbols/configuration: `__test_btf_split(bool multi)` builds a base BTF (`btf1`), a first split (`btf2`), and optionally a second split (`btf3` on top of `btf2`). It checks inherited pointer size, cross-split visibility rules, C dumping output, raw file writing via `btf_raw_write()`, and reparsing with `btf__parse_split()`.

Dependencies/integration: uses libbpf split-BTF APIs plus memstream dumping. Temp files are part of the round-trip validation.

Risks: exact raw `memcmp` between original and reparsed types assumes stable serialization. Multi-split coverage is narrow but sensitive to split-chain semantics.

Study notes: this is the best visible example here of how split BTF layers compose and how type IDs remain globally visible through the chain.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_sysfs.c`
Purpose: validates mmap and protection properties of sysfs-exposed kernel BTF blobs and reparses them directly from mapped memory.

Important symbols/configuration: `test_btf_mmap_sysfs()` checks page size, file size rounding, rejects writable/shared/oversized mmaps, verifies read-only private mapping, ensures `mprotect` cannot make the mapping writable/executable, checks page-tail zero padding, and finally parses via `btf__new_split(raw_data, btf_size, base)`.

Dependencies/integration: uses `/sys/kernel/btf/vmlinux`, `mmap`, `mprotect`, and libbpf BTF parsing. `base` is `NULL` in the only call site, so the parse is of a standalone BTF blob.

Risks: very kernel/filesystem specific; mmap permission semantics and sysfs implementation details are under test. Cleanup unmaps only `btf_size`, not rounded `end`, matching the chosen mapping length in the successful path.

Study notes: effectively tests the ABI expectations for zero-copy consumption of sysfs BTF.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_tag.c`
Purpose: covers declaration tags and type tags in standalone, vmlinux-backed, and module-backed loading scenarios, especially rejection/acceptance behavior for `__user` and `__percpu` annotations.

Important symbols/configuration: `test_btf_decl_tag()` and `test_btf_type_tag()` are simple skeleton-load smoke tests gated by rodata `skip_tests`. `load_btfs()` centralizes vmlinux/module BTF loading and skip logic for missing type tags. The `*_mod_user`, `*_vmlinux_user`, `*_mod_percpu`, and `*_vmlinux_percpu` helpers selectively disable autoloaded programs and assert load success or failure.

Dependencies/integration: depends on several generated skeletons and on `bpf_testmod` module BTF. Uses `bpf_program__set_autoload()` to isolate specific verification paths.

Risks: strongly environment-dependent; skips are normal if kernel/module BTF lacks the relevant tag kinds. Most behavioral meaning is on the unseen BPF verifier side.

Study notes: the visible harness mainly encodes which combinations should fail verifier/load checks based on where the tagged types come from.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_write.c`
Purpose: exhaustive construction test for libbpf BTF-writing APIs, plus BTF concatenation and split-BTF merge behavior.

Important symbols/configuration: `gen_btf()` incrementally builds almost every relevant kind and asserts field-level structure with accessor helpers and `btf_type_raw_dump()`. `test_btf_add()` validates final serialized order. `test_btf_add_btf()` appends a second full BTF with `btf__add_btf()`. `test_btf_add_btf_split()` merges two splits on a common base, then dedups duplicate typedefs.

Dependencies/integration: pure libbpf builder API test with `btf_helpers.h`.

Risks: this is a dense executable spec of writer behavior; any change to forward-reference acceptance, raw dumping, enum/fwd encoding, or dedup merge semantics will trip many assertions.

Study notes: `gen_btf()` is the best single reference in this subset for how each `btf__add_*` API is expected to behave, including invalid-input handling.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/build_id.c`
Purpose: tests `bpf_get_stack()`-style build ID collection behavior for resident versus paged-out text and for sleepable uprobes.

Important symbols/configuration: `subtest_nofault()` attaches `uprobe_nofault`, triggers helper binary `./uprobe_multi` in paged-in/out modes, and inspects `skel->bss->stack_nofault`. `subtest_sleepable()` does the same for `uprobe_sleepable`. `build_id` is preloaded with `read_build_id("uprobe_multi", ...)`.

Dependencies/integration: depends on the `test_build_id` skeleton and external helper executable `uprobe_multi`. `print_stack()` is diagnostic only.

Risks: relies on paging state and external command behavior. Expected distinction is `BPF_STACK_BUILD_ID_VALID` vs `BPF_STACK_BUILD_ID_IP` for nofault mode when build ID pages are unavailable.

Study notes: the visible logic documents the intended kernel contract difference between nofault and sleepable stack build-ID collection.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cb_refs.c`
Purpose: negative verifier tests for callback reference tracking and release semantics.

Important symbols/configuration: `cb_refs_tests[]` maps program names to expected verifier substrings. The harness opens the skeleton with a large kernel log buffer, enables exactly one target program, expects `cb_refs__load()` to fail, then checks `log_buf` contains the expected message.

Dependencies/integration: uses `cb_refs.skel.h`, `bpf_object_open_opts.kernel_log_*`, and `bpf_prog_test_run_opts` only if load unexpectedly succeeds.

Risks: verifier log text is not a stable ABI; message wording changes can fail the test without semantic regression. Comments already acknowledge allocation-insn numbers may vary within a small set.

Study notes: this file is about verifier diagnostics as much as verifier rejection.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cg_storage_multi.c`
Purpose: tests behavior of multiple cgroup-storage-backed programs in three models: egress-only, isolated by attach type, and shared across attach points.

Important symbols/configuration: helpers `assert_storage()`, `assert_storage_noexist()`, and `connect_send()` drive verification. `test_egress_only()`, `test_isolated()`, and `test_shared()` attach different skeleton programs to parent/child cgroups and assert invocation counts plus storage contents keyed either by `bpf_cgroup_storage_key` or raw cgroup ID.

Dependencies/integration: depends on cgroup/network helpers and three generated skeletons. Uses real UDP traffic between child cgroup processes and a local server.

Risks: behavior depends on hierarchical cgroup execution order and on BPF-side storage updates not visible here. The tests assume clean cgroup state and successful joins.

Study notes: useful for distinguishing isolated storage (`attach_type` included in key) from deliberately shared storage keyed only by cgroup identity.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup1_hierarchy.c`
Purpose: tests BPF access to cgroup v1 hierarchy ancestry/IDs through LSM-triggered validation paths.

Important symbols/configuration: `bpf_cgroup1()`, `bpf_cgroup1_sleepable()`, and `bpf_cgroup1_invalid_id()` all attach an LSM program first, then trigger it by attaching an fentry program; success or failure of the second attach is the observable outcome. `test_cgroup1_hierarchy()` configures classid/cgroup1 environment, obtains hierarchy ID for `"net_cls"`, and runs subtests varying ancestor cgroup ID/level and hierarchy ID.

Dependencies/integration: requires cgroup v1/classid test environment and the generated skeleton. Uses `bpf_program__set_attach_target()` for fentry.

Risks: this is infrastructure-heavy and somewhat indirect: the signal is attach success/failure, not runtime output. It depends on support for both LSM and fentry.

Study notes: the BSS fields being set before each subtest (`target_hid`, `target_ancestor_cgid`, `target_ancestor_level`) are the effective input API to the hidden BPF logic.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_ancestor.c`
Purpose: validates ancestor cgroup ID lookup from a TC egress program.

Important symbols/configuration: `setup_network()` creates a netns, brings up loopback, and attaches `log_cgroup_id` at egress. `send_datagram()` emits a single IPv6 UDP packet. `check_ancestors_ids()` compares four captured IDs against root, current, test cgroup, and zero for out-of-range level.

Dependencies/integration: uses `cgroup_ancestor.skel.h`, cgroup/network helpers, and tc attach APIs.

Risks: assumes stable ancestor ordering and that the process is joined to the intended cgroup before traffic. Network namespace setup failure dominates test fragility.

Study notes: the expected levels here are explicit: level 0 is root, then current namespace root/current/test cgroup lineage as observed by the hidden program.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_autodetach.c`
Purpose: checks asynchronous auto-detach of cgroup-attached programs after cgroup teardown and last-fd release.

Important symbols/configuration: `prog_load()` builds a trivial `BPF_PROG_TYPE_CGROUP_SKB` allow program. The test attaches two such progs to a cgroup, verifies traffic runs, intentionally holds extra memory (`malloc(4MB)`) to pin the original cgroup, closes program/cgroup FDs, removes the cgroup without explicit detach, then polls `bpf_prog_get_fd_by_id()` until programs disappear.

Dependencies/integration: uses raw program-loading helpers and cgroup environment helpers; traffic trigger is shell `ping`.

Risks: timing-sensitive due to asynchronous cleanup; loop waits up to ~5 seconds per program. It tests lifecycle behavior rather than packet semantics.

Study notes: the important invariant is that cgroup membership/object lifetime can outlive user FDs, but programs should still vanish once cleanup completes.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_multi.c`
Purpose: comprehensive test of multi-attach, override, replace, effective-program query, and detach behavior for cgroup skb programs across a cgroup hierarchy.

Important symbols/configuration: `prog_load_cnt()` builds programs that update a global array map plus cgroup/percpu-cgroup-storage before returning a configurable verdict. The main test sets up five nested cgroups, attaches seven programs with different flags, validates effective execution sums by pinging, exercises `bpf_prog_query()`, `BPF_F_QUERY_EFFECTIVE`, `ENOSPC`, program replacement with `bpf_prog_attach_opts()`, and targeted detach.

Dependencies/integration: raw instruction assembly, cgroup storage map creation, hierarchy helpers, and shell `ping`.

Risks: dense state machine with many branches; failures can stem from attach ordering rules, query semantics, or storage side effects. `map_fd` is static and reused across calls.

Study notes: the accumulated bitmask sums (`1 + 2 + 8 + 32`, etc.) are the main oracle for which effective programs ran after each hierarchy change.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_override.c`
Purpose: tests legacy single/override attach semantics across parent/child cgroups.

Important symbols/configuration: `prog_load()` returns trivial allow/drop cgroup skb programs. The test creates `/foo` and `/foo/bar/`, attaches drop with `BPF_F_ALLOW_OVERRIDE` to parent, confirms child inherits block until it attaches its own allow override, then exercises detach/re-attach combinations and invalid flag mixes.

Dependencies/integration: uses basic cgroup helpers and shell `ping`.

Risks: entirely behavior-driven by attach flag semantics; minimal introspection beyond ping success/failure. Path strings include a trailing slash for `BAR`, which the helpers must normalize consistently.

Study notes: this is the simpler precursor to the more advanced multi-attach tests.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_dev.c`
Purpose: validates BPF device-cgroup enforcement for mknod, read, and write permissions.

Important symbols/configuration: helper functions `test_mknod()`, `test_read()`, and `test_write()` wrap expected success or `EPERM`. The test joins a cgroup, loads `dev_cgroup.skel.h`, attaches `bpf_prog1`, then runs allow/deny subtests against known device nodes and majors/minors.

Dependencies/integration: real filesystem device operations plus cgroup BPF attachment.

Risks: depends on presence/behavior of `/dev/null`, `/dev/zero`, `/dev/random`, `/dev/urandom` and permission to create/remove test device nodes. A bare open on unauthorized devices is expected to fail before read/write.

Study notes: visible code shows policy outcomes but not rule logic; the hidden BPF program likely keys on type/major/minor tuples.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_get_current_cgroup_id.c`
Purpose: verifies a BPF program can obtain the current task’s cgroup ID and match user-space observation.

Important symbols/configuration: joins a test cgroup, loads and attaches `get_cgroup_id_kern`, sets `skel->bss->expected_pid`, triggers via `nanosleep`, then compares `skel->bss->cg_id` to `get_cgroup_id(TEST_CGROUP)`.

Dependencies/integration: relies on the skeleton’s chosen attach hook around `nanosleep` and on cgroup helpers.

Risks: narrow smoke test; if attachment target changes in the unseen program, the trigger syscall assumption matters.

Study notes: clean example of BSS-mediated input/output around a trace-style selftest.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_getset_retval.c`
Purpose: extensive coverage for errno/retval propagation APIs across cgroup `setsockopt` and `getsockopt` hooks, including defaulting, override precedence, legacy reject compatibility, ctx/helper synchronization, and hook exposure constraints.

Important symbols/configuration: many focused helpers (`test_setsockopt_set`, `test_setsockopt_override`, `test_getsockopt_retval_sync`, etc.) each attach one or more programs from dedicated skeletons, invoke socket ops, and inspect `invocations`, `retval_value`, `ctx_retval_value`, and `assertion_error`. `exposed_hooks[]` is generated from `cgroup_getset_retval_hooks.h` to assert load-time accept/reject behavior per hook.

Dependencies/integration: depends on three skeletons plus a live UDP socket in a joined cgroup.

Risks: semantics are subtle and order-dependent; these tests codify a specific contract for how helper-visible retval and syscall errno interact across multiple attached programs. Any kernel contract shift will fail exact assertions.

Study notes: this file is effectively the executable spec for the newer get/set-retval hook semantics.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_hierarchical_stats.c`
Purpose: integration test for cgroup hierarchical stats accumulation using rstat, a flushing BPF program, and pinned cgroup_iter readers.

Important symbols/configuration: `setup_bpffs()`, `setup_cgroups()`, `setup_cgroup_iter()`, and `attach_processes()` create the environment. `check_attach_counters()` reads pinned iterator outputs from bpffs and validates leaf counts and ancestor aggregation relationships. The comments describe the three-program design: counter, flusher, dumper.

Dependencies/integration: requires bpffs mountability, cgroup hierarchy creation, forking child processes into leaf cgroups, and `cgroup_hierarchical_stats.skel.h`.

Risks: infrastructure-heavy and dependent on rstat/kernel support. Output parsing from pinned iterator files is strict.

Study notes: although the BPF programs are unseen, the harness makes the aggregation model explicit: leaf counters sum into parents and ultimately root.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_iter.c`
Purpose: validates cgroup iterator attach validation and traversal orders, including preorder/postorder, ancestors, self-only, children, early termination, dead cgroup handling, and `css_task` integration.

Important symbols/configuration: `read_from_cgroup_iter()` attaches an iterator with `bpf_iter_attach_opts`, reads its FD to exhaustion, and compares against `expected_output`. Subtests set BSS knobs like `terminal_cgroup` and `terminate_early`. `test_walk_dead_self_only()` explicitly destroys the target cgroup after creating the iterator and waits through RCU grace periods.

Dependencies/integration: uses `cgroup_iter.skel.h`, `iters_css_task.skel.h`, cgroup helpers, and libbpf iter APIs.

Risks: output strings are exact and include prologue/epilogue framing. Dead-cgroup behavior is timing-sensitive and relies on explicit RCU synchronization sleeps.

Study notes: this is the main behavioral spec for `BPF_CGROUP_ITER_*` traversal modes.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_iter_memcg.c`
Purpose: tests a cgroup iterator that queries memcg statistics for the current cgroup.

Important symbols/configuration: `read_stats()` drives the iterator but expects no textual output; results are read from `skel->data_query->memcg_query`. `test_anon()`, `test_file()`, `test_shmem()`, and `test_pgfault()` each create a specific kind of memory activity and then assert the corresponding counters (`nr_anon_mapped`, `nr_file_pages`, `nr_file_mapped`, `nr_shmem`, `pgfault`) increased.

Dependencies/integration: depends on `cgroup_iter_memcg.skel.h`, memcg-aware kernel stats, cgroup helpers, and file/memfd/mmap syscalls.

Risks: counter changes are asserted only as `> 0`, which is robust but still assumes the activity is charged to the joined cgroup. File-backed behavior may vary with kernel/accounting configuration.

Study notes: the design pattern here is iterator-as-query, with results exposed through a custom data section instead of iterator output.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_link.c`
Purpose: tests link-based cgroup attachment lifecycle, mixing with legacy attachments, link updates, query behavior, and auto-detach after cgroup teardown.

Important symbols/configuration: `ping_and_check()` uses BSS counters `calls` and `alt_calls` to observe effective program set. The main test attaches the same program by links across a four-level hierarchy, queries effective program counts/IDs, mixes legacy and link attachments, updates linked programs to `egress_alt`, uses compare-exchange `bpf_link_update`, closes cgroup FDs before detaching links, and validates `link_info`.

Dependencies/integration: depends on `test_cgroup_link.skel.h`, cgroup helpers, and shell `ping`.

Risks: lifecycle-heavy and stateful; failures may be due to attach semantics, link update permissions, or cleanup behavior. It explicitly tests that links survive cgroup FD closure but not cgroup destruction.

Study notes: this file complements `cgroup_attach_multi.c` by covering the same space through the newer link abstraction.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_mprog_opts.c`
Purpose: tests ordered multi-program attach/detach/query APIs and option structs for both raw program and link-based cgroup attachment.

Important symbols/configuration: `assert_mprog_count()` is the shared oracle. `test_prog_attach_detach()` and `test_link_attach_detach()` cover ordering via `BPF_F_BEFORE`, `BPF_F_AFTER`, `BPF_F_LINK`, and expected revision sequencing. `test_preorder_*()` adds `BPF_F_PREORDER`. `test_invalid_attach_detach()` enumerates rejected option combinations and bad relatives.

Dependencies/integration: uses `cgroup_mprog.skel.h` and cgroup helpers; attachment type under test is `BPF_CGROUP_GETSOCKOPT`.

Risks: codifies low-level control-plane contracts, especially revision increments and ordering rules. Any kernel-side policy tweak will show up here immediately.

Study notes: this is the best visible reference for how the new opts-based cgroup multi-prog APIs are intended to be used.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_mprog_ordering.c`
Purpose: focused regression test for relative ordering semantics when attaching multiple parent-level cgroup programs, including the `relative_fd` path.

Important symbols/configuration: `run_getsockopt_test()` attaches `parent` then `parent_2` with `BPF_F_BEFORE`, optionally using `opts.relative_fd = prog_p_fd`, triggers `getsockopt(IP_TOS)`, and expects BSS `result[0] == 4 && result[1] == 3`.

Dependencies/integration: uses `cgroup_preorder.skel.h`, cgroup helpers, and a live TCP socket.

Risks: narrow but exact; assumes hidden BPF programs append ordered markers into `result`.

Study notes: complements `cgroup_preorder.c` by isolating parent-only ordering and relative-fd handling.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_preorder.c`
Purpose: tests preorder execution semantics across parent and child cgroups for multi-attached getsockopt programs.

Important symbols/configuration: `run_getsockopt_test()` attaches `child`/`child_2` first, verifies ordering with and without `BPF_F_PREORDER`, then adds `parent`/`parent_2` and checks combined execution order in `skel->bss->result`. `all_preorder` controls whether every attach uses preorder.

Dependencies/integration: uses `cgroup_preorder.skel.h`, cgroup helpers, and a socket exercised via `getsockopt(IP_TOS)`.

Risks: exact-order assertions depend on subtle execution semantics across hierarchy levels and per-cgroup program ordering.

Study notes: the two expected sequences document the intended interplay between local per-cgroup ordering and ancestor-before-descendant execution.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_skb_direct_packet_access.c`
Purpose: smoke test for direct packet access support when running a cgroup skb program through `bpf_prog_test_run_opts()`.

Important symbols/configuration: loads `cgroup_skb_direct_packet_access`, runs program `direct_packet_access` against a dummy `test_skb[64]`, expects return value `1`, and verifies BSS `data_end` was set.

Dependencies/integration: depends on the generated skeleton and prog-test-run support.

Risks: minimal coverage; mainly checks that direct packet access fields are populated in test-run context.

Study notes: useful as a narrow regression guard for test-run emulation, not network behavior.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_skb_sk_lookup.c`
Purpose: tests cgroup-based socket lookup gating for connection attempts.

Important symbols/configuration: `run_lookup_test()` starts an IPv6 TCP server, stores its port into BSS, then verifies a socket created outside the test cgroup times out while a socket created inside the cgroup connects successfully. `run_cgroup_bpf_test()` attaches `ingress_lookup` to the joined cgroup.

Dependencies/integration: uses `cgroup_skb_sk_lookup_kern.skel.h`, network helpers, and cgroup helpers. The outside socket is intentionally created before joining the cgroup.

Risks: assumes cgroup ID on an existing socket is immutable across process migration, which is the core test setup. Timeout behavior for the blocked connect is part of the oracle.

Study notes: the visible harness clarifies the cgroup distinction is socket-creation-time state, not current-task state.

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_storage.c`
Purpose: tests per-cgroup storage behavior in both normal packet-counting use and an out-of-bounds regression scenario.

Important symbols/configuration: `test_cgroup_storage()` joins a cgroup and netns, attaches `bpf_prog`, then uses repeated `ping` to verify every second packet is dropped and inspects the single storage entry through `bpf_map__get_next_key`, `lookup_elem`, and `update_elem`. `test_cgroup_storage_oob()` attaches `trigger_oob` and creates a socket to hit a `cgroup/sock_create` path that previously could OOB-read.

Dependencies/integration: uses `cgroup_storage.skel.h`, cgroup/network helpers, and actual packet traffic.

Risks: the normal test assumes only one storage key exists and that ping behavior is stable in the isolated namespace. The OOB test is mostly a crash/regression sentinel; success is “nothing bad happened.”

Study notes: the first test demonstrates live mutation of cgroup local storage from user space to perturb subsequent BPF behavior.
