# Research: sources/distcc/include_server/mirror_path_test.py

## Purpose
This unittest module isolates `MirrorPath.DoPath()` with a mocked filesystem so symlink replication and directory creation behavior can be verified without touching real fixture trees.

## Important APIs/Data Structures
- `MirrorPathTest`
- Mocked filesystem state stored in:
  - `self.directories`
  - `self.links`
  - `self.exists`
  - `self.realpaths`
- Test target: `self.mirror_path.DoPath(...)`

## Control Flow
`setUp()` creates cache objects and a `MirrorPath` rooted at a temporary directory. `test_MirrorPath()` then monkeypatches `os.path.isdir`, `os.path.exists`, `os.path.islink`, `os.makedirs`, `os.symlink`, and the canonicalization routine to model a tiny symlink graph. It verifies:
1. Mirroring `/a/link` creates `/root/a/link`.
2. Repeating the same mirror operation is idempotent.
3. Mirroring `/link/link` creates `/root/link` without duplicating already created directories.
4. Mirroring a plain file path `/a/b` after its parent is already mirrored has no extra effect.

## Dependencies
- Local modules: `basics`, `cache_basics`, `mirror_path`
- Stdlib: `os`, `os.path`, `shutil`, `tempfile`, `unittest`

## Integration Points
- Uses `SetUpCaches` products to construct `MirrorPath` in the same way production code does.
- Serves as the narrowest direct specification for the analyzer’s path-mirroring side effects.

## Risks
- The mocked filesystem model is intentionally minimal and does not cover system-directory skipping or `must_exist_dirs`.
- The test mutates global `os` functions and restores them manually; unexpected exceptions could leak patched behavior.

## Test/Build Signals
- Direct signal that `MirrorPath` remains idempotent and correctly mirrors symlink structure using canonicalized targets.
