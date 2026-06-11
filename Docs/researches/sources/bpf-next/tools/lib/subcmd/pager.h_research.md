# Research: sources/bpf-next/tools/lib/subcmd/pager.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/subcmd/pager.h`
Purpose: public interface for pager setup and column querying. Important symbols: `pager_init`, `setup_pager`, `pager_in_use`, `pager_get_columns`, `force_pager`. Dependencies/integration: included by option/help code to paginate usage output. Risks/study notes: API is thin and stateful; it assumes a single process-global pager.
