# Research: sources/bpf-next/include/linux/seq_file_net.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seq_file_net.h`
- Purpose: small seq_file extension for netns-aware proc/debug iterators.
- Important symbols/configuration: `struct seq_net_private` optionally stores `struct net *` plus tracking state under `CONFIG_NET_NS`; helpers `seq_file_net()` and `seq_file_single_net()` return the relevant namespace or `init_net`.
- Dependencies/integration/risk/study notes: integrates with network namespace lifetime tracking and seq_file private data conventions. Risk is private-data shape: `seq_file_net()` assumes `private` points to `seq_net_private`, while `seq_file_single_net()` assumes `private` is directly a `struct net *`. Study which helper matches the opener you are using.
