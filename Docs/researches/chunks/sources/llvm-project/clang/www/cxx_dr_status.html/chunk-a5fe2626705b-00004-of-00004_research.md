## `sources/llvm-project/clang/www/cxx_dr_status.html`

This chunk is the tail of Clang’s C++ Core Working Group defect report status web page. It is static HTML containing table rows for CWG issues roughly `2541` through `3189`, ending the table and document.

Purpose: document Clang’s implementation status for individual C++ defect reports, with each `<tr>` representing one CWG issue. Each row links to the issue page on `cplusplus.github.io` and the affected standard clause on `wg21.link`, records committee status such as `C++23`, `CD7`, `DR`, `DRWP`, `WP`, `NAD`, `open`, `review`, `drafting`, `accepted`, or `tentatively ready`, and records Clang status such as `Clang 18`, `Clang 20`, `No`, `Unknown`, `N/A`, `Partial`, `Not resolved`, or `Clang 23`.

Important structures:
- Row anchors use `id="<issue-number>"`, enabling direct intra-page links such as `#2877`.
- Status styling is encoded with CSS classes on rows or final cells: `open`, `unknown`, `full`, `none`, `na`, `partial`, `unreleased`, and `full-superseded`.
- Some unresolved rows include `<details><summary>Not resolved</summary>...` to capture partial or provisional Clang behavior, for example issue `2553`, `2554`, `2565`, `2770`, `2847`, and `2885`.
- Supersession is represented inline, for example issue `2621` is marked `Superseded by #2877`.

Dependencies are external documentation links only: `https://cplusplus.github.io/CWG/issues/...` and `https://wg21.link/...`. No script, generated-data marker, or build integration is visible in this chunk.

Integration role: this file is part of Clang’s public website documentation, not compiler implementation. It maps standardization defect reports to observable Clang support levels and is likely used by users and contributors to understand conformance coverage and pending language work.

Risks:
- Manual HTML table maintenance is error-prone: malformed rows, inconsistent class/status combinations, or stale issue statuses can mislead users.
- “Unknown” appears frequently and may mean either unimplemented, untested, or not evaluated; readers should not treat it as equivalent to “No.”
- Open issues with `<details>` may describe implemented historical resolutions even though the issue remains unresolved, so the final visible status alone is insufficient.
- Future Clang version labels such as `Clang 23` / `unreleased` are release-sensitive and can become stale.

Study notes: this chunk is useful as a C++ conformance index. For compiler work, search by CWG issue number or standard clause, then correlate the row’s Clang status with tests and semantic implementation elsewhere. The high density of `expr.const`, `basic.life`, modules, templates, explicit object parameters, and preprocessing entries highlights active areas where Clang behavior may depend on evolving wording rather than stable published standards.
