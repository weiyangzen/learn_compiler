# Research: sources/bpf-next/tools/testing/ktest/examples/test.conf

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/ktest/examples/test.conf`
- Purpose: generic physical-machine example built from shared includes.
- Important settings: `MACHINE`, optional `BOX`, serial `CONSOLE`, `TEST := patchcheck`, `MULTI := 0`, `BITS := 64`, `REBOOT := empty`, `DO_POST_BUILD := git reset --hard`, `POST_BUILD = ${SSH} 'rm -rf /lib/modules/*-test*'; ${DO_POST_BUILD}`.
- Dependencies/integration: includes `defaults.conf`, `patchcheck.conf`, `tests.conf`, `bisect.conf`, and `min-config.conf`; relies on user-provided local power-cycle scripts from `defaults.conf`.
- Risks: `POST_BUILD` combines a remote cleanup and a local hard reset, so running against a dirty tree can destroy local changes if used unmodified.
- Study notes: illustrates the intended layering model: machine-specific base config + shared include libraries.
