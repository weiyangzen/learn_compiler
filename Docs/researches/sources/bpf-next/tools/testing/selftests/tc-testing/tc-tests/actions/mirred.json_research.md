# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/mirred.json

Source group: `group-004669-1cb26ced2a91`
Grouped report: `Docs/researches/groups/group-004669-1cb26ced2a91_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/mirred.json`
- Purpose: declarative selftests for `tc` `mirred` action parsing and observable behavior across device mirroring/redirect and block redirection.
- Important configuration: every case uses the tc-testing schema fields `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, and either `matchPattern` or `matchJSON`; many tests flush `action mirred` first and require `nsPlugin`. `dependsOn` gates `blockid` coverage on CLI support.
- Coverage highlights: egress/ingress mirror vs redirect, control actions (`pass`, `pipe`, `continue`, `reclassify`, `drop`, `jump`), cookies, `no_percpu`, 32-bit index bounds, duplicate index rejection, invalid direction/action/device, replace/delete flows, batch add/delete of 32 actions, block redirection JSON output, and loop/self-redirect packet stats via `-s`.
- Dependencies/integration role: binds tc action tests to namespace-aware harness variables like `$TC`, `$IP`, `$DEV1`, `$DUMMY`; block tests depend on qdisc creation and JSON output format from `tc -j`; filter tests integrate with live traffic via `ping`.
- Risks: regexes are tightly coupled to tc text formatting; JSON expectations assume exact field names/defaults like `not_in_hw` and redirect default control becoming `stolen`; shell-loop batch tests depend on quoting and `bash`; loop tests are timing-sensitive because they assert single packet/overlimit counters.
- Study notes: this file is the broadest `mirred` contract visible here, especially around default control semantics (`mirror` => `pipe`, `redirect` => `stolen`) and mutual exclusivity of `dev` vs `blockid`.
