# Research: sources/binutils-gdb/src-release.sh

Source group: `group-000667-d6f0eeb90bf2`
Grouped report: `Docs/researches/groups/group-000667-d6f0eeb90bf2_research.md`

## `sources/binutils-gdb/src-release.sh`
- Purpose: top-level release engineering script for producing `gas`, `binutils`, `gold`, `gdb`, and `sim` release tarballs from the monorepo.
- Important symbols/configuration: tool variables (`BZIPPROG`, `XZPROG`, `SHA256PROG`, etc.); support-file manifests `DEVO_SUPPORT` and `ETC_SUPPORT`; `getver`, `clean_sources`, `do_proto_toplev`, `do_sha256sum`, `do_tar`, compressor helpers, and per-release functions like `binutils_release()` and `sim_release()`.
- Dependencies: Bash, `git`, autotools-generated `configure`/`Makefile.in`, `make`, `msgfmt`, `tar`, selected compressors, and package-specific version scripts like `create-version.sh`.
- Integration role: assembles a release staging tree by configuring the repo, generating `diststuff/info`, symlinking only selected directories/files into `proto-toplev`, adding checksums, then creating compressed tarballs.
- Risks: `clean_sources()` refuses any tracked changes and then runs `git clean -fdx`, so it is intentionally destructive to untracked files; the script edits top-level `Makefile.in` and `configure.ac` in-place after cleaning; the `eval` used while walking `git ls-tree` makes path handling brittle if odd filenames appear.
- Study notes: the release split is manifest-driven, not generated from dependency analysis. `sim_release()` notably reuses `gdb` versioning (`verdir=gdb`) and includes a targeted subset of dirs rather than the full tree.
