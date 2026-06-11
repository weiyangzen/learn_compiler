## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/mirred.json`
- Purpose: declarative selftests for `tc` `mirred` action parsing and observable behavior across device mirroring/redirect and block redirection.
- Important configuration: every case uses the tc-testing schema fields `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, and either `matchPattern` or `matchJSON`; many tests flush `action mirred` first and require `nsPlugin`. `dependsOn` gates `blockid` coverage on CLI support.
- Coverage highlights: egress/ingress mirror vs redirect, control actions (`pass`, `pipe`, `continue`, `reclassify`, `drop`, `jump`), cookies, `no_percpu`, 32-bit index bounds, duplicate index rejection, invalid direction/action/device, replace/delete flows, batch add/delete of 32 actions, block redirection JSON output, and loop/self-redirect packet stats via `-s`.
- Dependencies/integration role: binds tc action tests to namespace-aware harness variables like `$TC`, `$IP`, `$DEV1`, `$DUMMY`; block tests depend on qdisc creation and JSON output format from `tc -j`; filter tests integrate with live traffic via `ping`.
- Risks: regexes are tightly coupled to tc text formatting; JSON expectations assume exact field names/defaults like `not_in_hw` and redirect default control becoming `stolen`; shell-loop batch tests depend on quoting and `bash`; loop tests are timing-sensitive because they assert single packet/overlimit counters.
- Study notes: this file is the broadest `mirred` contract visible here, especially around default control semantics (`mirror` => `pipe`, `redirect` => `stolen`) and mutual exclusivity of `dev` vs `blockid`.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/mpls.json`
- Purpose: tc-testing vectors for `mpls` action subcommands `dec_ttl`, `pop`, `push`, and `mod`.
- Important configuration: common harness schema plus pervasive flush-on-setup. Output verification is mostly regex against `tc actions list/get action mpls`; cookie handling is explicitly tested, including a max-length-looking hex payload.
- Coverage highlights: accepted control actions for `dec_ttl` (`pipe`, `pass`, `drop`, `reclassify`, `continue`, `jump`, `trap`); `pop` requires `protocol`; `push` requires `label` and defaults to `protocol mpls_uc`; `mod` validates field-wise MPLS metadata edits (`label`, `tc`, `ttl`, `bos`). The suite exercises upper/lower bounds and illegal combinations for label/tc/ttl/bos/protocol.
- Dependencies/integration role: this is parser/pretty-printer coverage for tc’s MPLS action frontend, not packet-path validation; replace/delete/flush tests ensure action lifecycle behavior remains stable under the tc action API.
- Risks: assertions depend on exact textual normalization such as `push` rendering `protocol mpls_uc`, `mod` rendering as `modify`, and numeric conversions (`0xfffff` => `1048575`); no JSON verification here, so tests are more exposed to formatting churn.
- Study notes: visible invariants include reserved/invalid MPLS label handling (`label 3` rejected for `mod`), strict TTL range `1..255`, TC range `0..7`, BOS range `0..1`, and prohibition on irrelevant fields for `dec_ttl`/`pop`.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/nat.json`
- Purpose: selftests for `nat` action creation, replacement, and deletion on ingress and egress.
- Important configuration: all cases require `nsPlugin`; verification is regex-based against `ls`/`get`; default source prefix renders as `/32`, while keywords `default`, `any`, and `all` render as `0.0.0.0/0`.
- Coverage highlights: both directions, control actions (`pipe`, `continue`, `reclassify`, `jump`, `drop`, default `pass`), cookie support, 32-bit index max/overflow, invalid IP parsing, invalid extra argument rejection, replace rejection for `goto chain`, and delete success/failure by index.
- Dependencies/integration role: these cases define the expected tc CLI contract for NAT action argument parsing and output normalization; they are narrower than runtime datapath tests because they do not inject traffic.
- Risks: output matching assumes exact spacing (`action order ...:  nat ...`) and normalization of IP/prefix text; invalid-IP tests only observe absence of stored action, not stderr diagnostics.
- Study notes: the file makes direction-specific syntax obvious: `nat <ingress|egress> <old> <new> [control] [index] [cookie]`, with wildcard aliases accepted only for the first address operand.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/pedit.json`
- Purpose: extensive parser/encoding coverage for `pedit`, including raw offset-based edits and layered protocol-field edits.
- Important configuration: categories distinguish `raw_op` and `layered_op`; verification commonly greps `key` lines, so tests target the internal key decomposition rendered by tc. Both `pedit` and `pedit ex` forms appear.
- Coverage highlights: raw `munge offset` on `u8/u16/u32`, alignment failures, negative offsets, `set/add/clear/invert/preserve/retain`, `at ... offmask shift`, multi-key packing rules, and mixed raw/layered sequences. Layered coverage spans Ethernet, IPv4, IPv6, TCP, UDP, and beyond-IP fields like ports, ICMP, flags, traffic class, flow label, payload length, etc.
- Dependencies/integration role: this file is effectively the visible spec for tc’s pedit frontend-to-key translation, validating how high-level field names become encoded offsets, values, and masks in action dumps.
- Risks: extremely format-sensitive regexes couple to byte-order presentation, key ordering, offset labels like `ipv4+8` vs bare numeric offsets, and mask semantics; failures may stem from harmless pretty-printer changes rather than real behavioral regressions.
- Study notes: the main thing to learn here is encoding strategy: layered edits are lowered into one or more 32-bit key operations with masks representing preserved bits; several invalid cases document range/alignment limits better than prose would.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/police.json`
- Purpose: selftests for `police` action rate-limiter configuration, lifecycle operations, and control semantics.
- Important configuration: setup almost always flushes `action police`; verification uses text output from `ls`, `show`, or `get`. Some regexes intentionally accept multiple normalized burst renderings like `(1024Kb|1Mb)`.
- Coverage highlights: basic rate/burst/index creation, duplicate index rejection, optional `mtu`, `peakrate`, `overhead`, `linklayer`, `cookie`, max index, per-control action tests (`continue`, `drop`, `ok`=>`pass`, `reclassify`, `pipe`), `conform-exceed` textual and numeric forms, invalid rate/burst/peakrate/mtu parsing, replace rejection for `goto chain`, pps policing via `pkts_rate/pkts_burst`, invalid mixed bps+pps, and `skip_hw`.
- Dependencies/integration role: this file checks tc userspace normalization of policing parameters and action-state enumeration; it also documents default fields that appear even when not specified, such as default `mtu 2Kb` in many outputs.
- Risks: the suite is very printer-coupled, especially around unit normalization (`Kb`, `Mb`, `Mbit`) and default formatting; one invalid `goto chain` verify pattern expects index `0x5a` after creating index `90`, showing dependence on hexadecimal rendering knowledge.
- Study notes: visible contracts include `peakrate` requiring `mtu`, `goto chain` being invalid in this action context, and pps mode being mutually exclusive with traditional rate/burst mode.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/sample.json`
- Purpose: coverage for `sample` action argument validation, replacement, and deletion.
- Important configuration: mandatory arguments are `rate` and `group`; default control appears as `pipe`; optional `trunc`, `index`, and `cookie` are validated through `get`/`list`.
- Coverage highlights: supported controls (`continue`, `drop`, `reclassify`, `pipe`, `jump`, default/pass on replace fixture), required-argument failures, 32-bit max tests for `rate`, `group`, `trunc`, and `index`, invalid overflow cases, replace flows for each major argument, delete by valid/invalid index, and `goto chain` rejection on replace.
- Dependencies/integration role: this file defines the expected userspace CLI contract for packet sampling configuration, including tc’s printed representation `rate 1/N group G`.
- Risks: duplicate test names/content appear for missing `group` (`4203` and `14a7`), which is harmless for JSON but weakens uniqueness; regexes depend on exact pretty-printing of `trunc_size` and default control text.
- Study notes: the file shows `sample` is mostly a compact argument parser test surface; unlike `mirred` or `pedit`, no runtime traffic verification or JSON output checks appear.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/simple.json`
- Purpose: lightweight action-lifecycle tests for the `simple` action and batch rollback behavior.
- Important configuration: payload is `sdata "..."`; verification is entirely text-based against `Simple <...>` dumps. Standard flush-first setup is used, with `nsPlugin` required throughout.
- Coverage highlights: add, change, duplicate index rejection, list, delete, flush, replace rejection for `goto chain`, and two important cleanup tests that validate failed batch `add`/`change` operations do not leave residual actions behind.
- Dependencies/integration role: acts as a small-surface regression target for generic action CRUD and transactional batch semantics in tc-testing.
- Risks: string-matching depends on preserved capitalization and angle-bracket formatting in tc output; batch cleanup tests infer transactional behavior indirectly by attempting later successful adds.
- Study notes: this file is a good reference for tc-testing’s handling of multi-action commands in one CLI invocation, especially rollback expectations after partial failure.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/skbedit.json`
- Purpose: parser/lifecycle tests for `skbedit` metadata rewriting.
- Important configuration: supported knobs visible here are `mark[/mask]`, `prio`/`priority`, `queue_mapping`, `ptype`, `inheritdsfield`, control actions, `index`, and `cookie`; batch tests compose many actions in a single `tc actions add/del`.
- Coverage highlights: 32-bit mark and index boundaries, mark-mask parsing and invalid formats, replacing a mask, priority parsing, queue mapping max-range rejection, accepted packet types (`host`, `otherhost`, plus list fixture uses `broadcast`), control actions (`pipe`, `reclassify`, `pass`, `drop`, `jump`, `continue`), cookies, list/flush/delete, invalid `goto chain` replace, and 32-action batch add/delete with all parameters.
- Dependencies/integration role: validates tc’s CLI/frontend behavior for skb metadata edits and its ability to marshal many action instances in one command.
- Risks: text output spacing varies across regexes (`skbedit  mark` vs `skbedit queue_mapping`), making the file sensitive to formatter changes; batch tests depend on shell quoting and parser acceptance of combined parameters order.
- Study notes: this file shows that `prio` and `priority` are interchangeable in the CLI surface, and that `mark` supports explicit masks while `queue_mapping` appears bounded to 16 bits.

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/skbmod.json`
- Purpose: selftests for `skbmod` layer-2 packet modification actions.
- Important configuration: visible operations are `set dmac`, `set smac`, `set etype`, `swap mac`, and `ecn`, combined with standard control actions, `index`, and `cookie`.
- Coverage highlights: valid/invalid MAC parsing, valid/invalid EtherType width, swap-mac, control actions (`pipe`, `reclassify`, `drop`, `continue`, `pass`), cookie support, list/get/delete/flush, invalid `goto chain` replace, and ECN marking.
- Dependencies/integration role: defines userspace syntax and expected dump formatting for skb modifier actions; unlike `pedit`, it stays at semantic operation level rather than exposing key encodings.
- Risks: output regexes rely on case-normalization behavior for MACs and EtherType (`0xFEFE`, lowercased MAC on get/list), so printer normalization changes could break tests without semantic regressions.
- Study notes: this file documents that `skbmod` defaults to `pipe` when control is omitted, and that MAC-setting and EtherType-setting are mutually separate subcommands rather than generic field syntax.
