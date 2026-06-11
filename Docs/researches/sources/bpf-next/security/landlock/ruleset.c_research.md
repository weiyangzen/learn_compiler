# Research: sources/bpf-next/security/landlock/ruleset.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/ruleset.c`
Purpose: core ruleset/domain storage engine using per-key red-black trees plus layered access stacks. Important symbols: ruleset/rule construction (`create_ruleset()`, `create_rule()`), key typing/root selection (`is_object_pointer()`, `get_root()`), insertion/update/merge (`insert_rule()`, `landlock_insert_rule()`, `merge_tree()`, `merge_ruleset()`), inheritance (`inherit_tree()`, `inherit_ruleset()`), lifecycle (`free_ruleset()`, `landlock_put_ruleset()`, `landlock_put_ruleset_deferred()`), domain creation (`landlock_merge_ruleset()`), lookup (`landlock_find_rule()`), and access evaluation helpers (`landlock_unmask_layers()`, `landlock_init_layer_masks()`). Dependencies: `access.h`, `domain.h`, `limits.h`, `object.h`, `ruleset.h`, rbtrees, workqueues. Integration role: authoritative representation of user-created rulesets and stacked domains across FS and net keys. Risks/study notes: insertion semantics differ between plain rulesets (OR/extend) and merged domains (AND/stack); comments around layer numbering are important because `level==0` is overloaded as “plain ruleset update”.
