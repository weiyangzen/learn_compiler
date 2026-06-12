# Research: sources/distcc/packaging/googlecode_upload.py

## Purpose
`googlecode_upload.py` is a release-publishing helper for uploading distcc artifacts to the legacy Google Code file hosting service. It derives human-readable summaries and labels from artifact names, builds multipart upload requests, and performs authenticated HTTPS uploads.

## Important APIs/Data Structures
- Core functions:
  - `extract_version(project, file_paths)` infers a release version from archive filenames.
  - `derive_summary_and_labels(file_path, package, version)` maps artifact types to upload descriptions and Google Code labels.
  - `get_svn_config_dir()` and `get_svn_auth(project_name, config_dir)` attempt to reuse Subversion credentials.
  - `upload(file, project_name, user_name, password, summary, labels=None)` performs the HTTPS POST.
  - `encode_upload_request(fields, file_path)` constructs the `multipart/form-data` body.
  - `upload_find_auth(...)` wraps upload attempts with credential discovery and retry logic.
  - `main()` parses CLI options and uploads all requested files.
- Key data structures:
  - `(summary, labels)` tuples returned by `derive_summary_and_labels`.
  - Multipart form field lists like `[('summary', summary), ('label', ...)]`.
  - Return tuple `(http_status, http_reason, file_url)` from `upload(...)`.

## Control Flow
- `main()` parses options, hard-codes the project as `distcc`, asks the user for a username and Google Code password, and derives a shared release version from the provided file list.
- For each file, it calls `derive_summary_and_labels(...)`; failures to classify the file are counted and skipped.
- Successful classification produces the upload summary and labels, which are passed to `upload(...)`.
- `upload(...)` strips the domain from `user_name` if needed, encodes metadata and file contents with `encode_upload_request(...)`, then sends a `POST` request to `https://<project>.googlecode.com/files` using HTTP Basic authentication.
- `upload_find_auth(...)` contains an alternate flow that tries to read Subversion credentials and retries on authentication failure, but the current `main()` path bypasses it due to an in-file note that the functionality is broken.
- At the end, `main()` prints per-file success/failure messages and returns the number of failed uploads as the process exit status.

## Dependencies
- Python 2 era standard-library modules: `httplib`, `optparse`, `getpass`, `base64`, `sys`, `re`, `os.path`.
- Optional integrations:
  - `win32com` on Windows for locating the Subversion config directory.
  - `svn.core` bindings for reading cached Subversion auth data.
- External dependency on the now-defunct Google Code hosting endpoint and its upload/authentication behavior.

## Integration Points
- Fits after release artifact generation from the packaging scripts, using naming conventions from `.tar.gz`, `.zip`, `.rpm`, and `.deb` outputs to derive labels.
- Encodes distcc-specific artifact taxonomy, distinguishing client, server, source, development, Linux, and Windows packages.
- Would historically have been part of a release engineer’s manual publishing workflow.

## Risks
- The script targets Google Code, which is shut down; the network endpoint and credential workflow are obsolete, so the operational path is effectively dead.
- It is written for Python 2 (`print` statements, `httplib`, old exception syntax), so running it under Python 3 will fail without porting.
- `encode_upload_request(...)` reads each file fully into memory, which is simple but inefficient for large release artifacts.
- Credential handling is legacy HTTP Basic auth against a service-specific password, and the in-file comment already marks the SVN credential-discovery path as broken.

## Test/Build Signals
- There is no local unit-test harness here; practical validation historically meant a successful HTTP `201` response and a returned file URL.
- Today, static signals are stronger than runtime ones: Python 2 compatibility requirements and the dead Google Code endpoint indicate the script is archival packaging infrastructure.
- The classification helpers can still be sanity-checked locally by inspecting whether expected filenames map to the right summaries and labels.
