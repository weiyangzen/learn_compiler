## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/tunnel_key.json`
- Purpose: declarative `tc action tunnel_key` coverage for add/replace/delete/list/flush flows, mostly exercising CLI parsing and dump formatting for `set` and `unset`.
- Important fields/config: every case uses the tc-testing schema (`id`, `name`, `category`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, `teardown`); `plugins.requires` is consistently `nsPlugin`; one case gates on `dependsOn` by grepping `tunnel_key help` for `nofrag`.
- Coverage focus: mandatory `src_ip`/`dst_ip`, optional `dst_port`, `cookie`, `csum`/`nocsum`, `continue`/`pass`/`jump`/`goto chain`, `no_percpu`, `nofrag`, index/id numeric bounds, and Geneve option serialization/validation (`geneve_opts` with class/type/data length checks).
- Dependencies/integration role: depends on `$TC` plus a namespace-capable harness; verifies integration between tc userspace parsing, action persistence/index lookup, and tc’s text dump normalization (`key_id`, `geneve_opt[s]?`, optional `jumps`, control verbs).
- Risks and study notes: output matching is regex-fragile because dumps normalize names (`id` vs `key_id`) and may reorder tokens; there are visible inconsistencies worth checking during study, including `"$TC action flush action tunnel_key"` in the `nofrag` setup and delete/setup cases that create `set` actions without an explicit `id` even though earlier cases treat `id` as mandatory.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/vlan.json`
- Purpose: selftest matrix for `tc action vlan`, covering `pop`, `push`, `modify`, replace/delete/flush, cookies, batching, and action-control opcodes.
- Important fields/config: uniform tc-testing JSON schema with `plugins.requires = nsPlugin`; commands exercise opcode verbs (`pipe`, `pass`, `drop`, `reclassify`, `continue`, `jump`, `trap`) plus VLAN attributes `id`, `protocol`, `priority`, `index`, `cookie`, and `no_percpu`.
- Coverage focus: protocol validation (`802.1Q`, `802.1AD`), VLAN ID and PCP bounds, index bounds, invalid modes/protocols, replace semantics, and multi-action batch operations built with inline `bash -c` loops for 32-object add/delete runs.
- Dependencies/integration role: integrates tc action parsing with kernel action storage/dump formatting; batch cases specifically probe multi-action transaction parsing via `$TC actions add`/`del` with repeated `action vlan ...` fragments.
- Risks and study notes: two successful `modify` tests (`ba5b`, `6812`) use `matchCount: "0"`, which reads like an expected-mismatch sentinel or stale regex rather than a normal positive assertion; batch cases depend on shell quoting and `seq`; teardown is omitted in several negative cases, so cleanup relies on namespace isolation.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/basic.json`
- Purpose: broad parser/serializer test suite for the `basic` classifier, especially ematch grammar and how tc reprints normalized match expressions.
- Important fields/config: all cases attach an ingress qdisc on `$DEV1`, then use `basic match '...'` with either `classid` or action chains; key syntactic families are `cmp(...)`, `u32(...)`, and `canid(...)`, plus boolean composition (`not`, `and`, `or`) and `trans`/layer selectors.
- Coverage focus: `cmp` over link/network/transport layers, single and multiple actions, `u32` subgrammar for `u8/u16/u32` widths with positive/negative/nexthdr-relative offsets, invalid numeric/mask/offset forms, and CAN ID matching for SFF/EFF combinations and masks.
- Dependencies/integration role: these tests validate tc’s front-end grammar, normalization rules in dumps (`layer link` -> `layer 0`, masked/shifted `u32(...)` rewrites, canonical CAN ordering), and interaction with generic actions like `gact` and `skbedit`.
- Risks and study notes: many assertions depend on exact normalized print forms rather than raw input syntax, so serializer changes can break them without functional regressions; some counts are format-sensitive rather than object-sensitive, such as the dump test expecting `3` matches after apparently creating only two filters, which suggests the printed layout itself is part of the contract being tested.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/bpf.json`
- Purpose: targeted coverage for the `bpf` classifier in both classic BPF bytecode mode and eBPF object-file mode.
- Important fields/config: cBPF cases pass inline `bytecode '4,...'`; eBPF cases reference `$EBPFDIR/action-ebpf` and a named ELF section (`action-ok` or `action-ko`); setup always creates ingress on `$DEV1`.
- Coverage focus: valid/invalid cBPF bytecode acceptance, valid/invalid eBPF section loading, replace semantics for cBPF programs, delete semantics, and multi-filter listing.
- Dependencies/integration role: bridges tc CLI parsing with the kernel BPF loader/verifier and tc dump formatting; regexes explicitly allow optional `jited` markers and match returned program tags, which makes this file ABI-adjacent compared with the purely syntactic JSON suites.
- Risks and study notes: outcomes depend on external artifacts and verifier behavior (`$EBPFDIR/action-ebpf`, kernel BPF support, JIT state); invalid-object and invalid-bytecode exit codes differ (`1` vs `2`), so this file also documents user-visible error classification, not just success paths.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/cgroup.json`
- Purpose: `cgroup` classifier coverage that largely mirrors `basic.json` but swaps `classid`-driven behavior for explicit actions and `filter show` verification.
- Important fields/config: common ingress setup on `$DEV1`, `plugins.requires = nsPlugin`, and repeated use of `cmp`, `u32`, and `canid` ematches with `action drop/pass/pipe` or chained actions.
- Coverage focus: layer-specific `cmp` matches, boolean composition, `u32` grammar edge cases, CAN ID matching, replace, and delete.
- Dependencies/integration role: exercises the `cgroup` classifier’s acceptance of the same ematch language used by `basic`, plus integration with generic tc actions and dump formatting under `filter show`.
- Risks and study notes: this file shows visible copy/paste drift that weakens some assertions, including a case categorized as `drop` instead of `cgroup`, a negative `u32` case that uses `basic match` in `cmdUnderTest`, and a delete verification regex looking for `gt 8` even though setup created `gt 10`; those are good candidates to treat as research flags rather than reliable spec.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/flow.json`
- Purpose: declarative tests for the `flow` classifier, centered on key selection and arithmetic/bitwise transformations used for classification hashing/mapping.
- Important fields/config: ingress setup on `$DEV1`; main syntax families are `map key ...` and `hash keys ...`, with operations `and`, `or`, `xor`, `rshift`, and `addend`; some cases add `divisor`, `baseclass`, `match`, and `action`.
- Coverage focus: a wide list of selectable keys (`dst`, `src`, `proto`, `proto-src`, `proto-dst`, `iif`, `priority`, `mark`, `nfct*`, `rt-classid`, `sk-uid`, `sk-gid`, `vlan-tag`, `rxhash`), list/show, change/replace/delete, and one combined classifier/action/ematch case.
- Dependencies/integration role: validates tc’s flow-classifier parser and the dump format that expands numeric operations (`rshift 0x1f` prints as `31`) while binding classification results to `baseclass`.
- Risks and study notes: there is minor metadata drift, including two tests named “nfct-src” where one actually targets `nfct-dst`; the delete case verifies absence with a regex containing `addend 0x88`, which does not match the created object and therefore proves less than it appears.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/flower.json`
- Purpose: stress and concurrency coverage for the `flower` classifier, plus a small set of single-filter behavioral checks.
- Important fields/config: uses `$DEV2`, `$BATCH_DIR`, `$BATCH_FILE`, helper scripts `tdc_multibatch.py` and `tdc_batch.py`, and parallel execution through `xargs -P`; categories explicitly include `concurrency` for the large-scale cases.
- Coverage focus: add/delete/replace of 100k to 1M flower filters, concurrent replace/delete over the same range, mixed add/delete and replace/delete from the same table, max-handle insertion, duplicate-key rejection, terse dump (`-br`) behavior, and shared-action fanout to 1M filters.
- Dependencies/integration role: this file tests scaling behavior and race handling across tc batch mode, external batch generators, filter-table locking, and action reference sharing; it is the strongest harness-level integration file in the subset.
- Risks and study notes: these cases are highly environment-sensitive because they assume large memory/time budgets and stable parallelism; one concurrent delete test explicitly expects shell exit `123`, signaling partial per-command failures from parallel deletion even when final kernel state is correct.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/filters/fw.json`
- Purpose: extensive coverage for the `fw` classifier, including handle/mask parsing, protocol/prio/classid semantics, action attachment by value and reference, replacement, and deletion selectors.
- Important fields/config: all cases use ingress on `$DEV1` unless explicitly testing class/qdisc integration; syntax under test includes `handle` with optional masks, `prio`, `protocol`, `classid`/`flowid`, action forms (`ok`, `continue`, `pipe`, `drop`, `reclassify`, `jump`, `goto chain`, `police`), `cookie`, and explicit action `index`.
- Coverage focus: numeric boundary checks for prio/handle/mask, hex vs decimal parsing, omitted mandatory arguments, protocol variants (`all`, `ip`, `ipv6`, `arp`, `802_3`), duplicate priority conflicts across protocols, shared action indexes, police parameters including `linklayer atm`, broad delete selectors, and replace behavior preserving references to classes.
- Dependencies/integration role: this file ties together tc filter parsing with generic actions, policing, qdisc/class hierarchy, and reference counting; the last two cases explicitly probe whether replacing an `fw` filter preserves or clears class references in the scheduler tree.
- Risks and study notes: there are visible documentation-quality issues, such as test names calling `65535` a “32-bit maximum” for `prio`, a typoed `verifyCmd` missing `get` for the invalid-parent case, and some negative-delete assertions that validate survival via only loosely related regexes; still, the file is valuable as a map of user-visible `fw` syntax and lifecycle behavior.
