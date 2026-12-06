# Workspace

Agents are always started from this directory (`~/root/workspace`), not from inside a specific repo. This is a workspace root that contains many independent repos, so you can see all of them at once for context.

## Layout

- `repos/<group>/<repo>/`: separate Git repos, grouped into these folders:
  - `repos/archive/`: old repos that are no longer used. Ignore this directory: don't search, read, or change anything in it unless the user asks.
  - `repos/work/`: work repos
  - `repos/personal/`: personal repos
  - `repos/demos/`: demo projects for videos and tutorials
  - `repos/tmp/`: scratch and throwaway projects
- Other top-level folders: not repos. Reference files kept here so agents have them as context.

## Working here

- Each repo under `repos/` has its own Git history, its own dependencies, and possibly its own `AGENTS.md`/`CLAUDE.md`. Before working in a repo, read its instructions file and README.
- Find out which repo a task is about. If that isn't clear, ask the user instead of guessing.
- Run Git, package-manager, build, and test commands from inside the target repo (`cd repos/<group>/<repo> && ...`), not from the workspace root.
- The workspace root is a Git repo too, but its `.gitignore` ignores everything except `AGENTS.md`, `README.md`, `LICENSE` and the `.gitignore` itself. Don't commit repo work to it.
- Tasks may span several repos. Keep changes scoped to the right repo, and say which repos you touched.
