# Research: sources/binutils-gdb/gdb/contrib/ari/gdb_find.sh

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/contrib/ari/gdb_find.sh`
- Produces the file list ARI should inspect.
- Important behavior: prunes `testsuite`, `gdbserver`, `gdbtk`, `gnulib`, generated parser/stub files, then prints `*.[lyhc]` files sorted.
- Dependencies/integration: standard `find`/`sort`; upstream input for `gdb_ari.sh` and `update-web-ari.sh`. Risk is that pruning is policy-coded here, so coverage changes require script edits.
