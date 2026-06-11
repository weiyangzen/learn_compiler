# Research: sources/bpf-next/tools/testing/selftests/proc/setns-dcache.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/setns-dcache.c`
- Purpose: regression test that `setns(CLONE_NEWNET)` changes `/proc/net` content even if the old proc dentry is cached.
- Important symbols: parent creates distinguishing AF_UNIX socket in first netns, child unshares a second netns, parent opens `/proc/net/unix` before `setns()`, then after switching expects only the header line.
- Dependencies/integration: network namespaces, `setns`, procfs `/proc/net/unix`, and dcache coherency.
- Risks/study notes: comment notes `CONFIG_UNIX` dependency; it validates by full-file equality with the empty-namespace header.
