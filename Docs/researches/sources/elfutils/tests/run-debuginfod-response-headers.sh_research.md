# Research: sources/elfutils/tests/run-debuginfod-response-headers.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuginfod-response-headers.sh`
- Purpose/integration: end-to-end debuginfod test for PR27277 response headers and malformed-header robustness. It builds a tiny ELF, starts `debuginfod` with indexed filesystem/RPM inputs (`-F -R -d $DB -p $PORT1 -t0 -g0`), waits on metrics via helper functions from unavailable `debuginfod-subr.sh`, then drives `debuginfod-find -vvv` and inspects verbose logs for `X-DEBUGINFOD-FILE`, `X-DEBUGINFOD-SIZE`, and `X-DEBUGINFOD-ARCHIVE`.
- Risks/study notes: tightly coupled to verbose log text, metrics names, and GNU userland tools (`stat -c%s`, `grep -i`). The `socat` malformed-header path is intentionally permissive (`|| true`) and the fixed `sleep 5` is timing-sensitive.
