# Vercel fork approval test

This repository is an owned, harmless deployment used to check whether a pull request from an outside GitHub account starts a Vercel preview build before the project owner approves it.

It contains no credentials, secrets, exploit code, or production application data. The expected result with Vercel Git Fork Protection enabled is an approval gate before deployment.

The owner push to `main` is a control: it confirms that the repository's Git connection can trigger a Vercel deployment before testing a fork pull request.

Outside fork probe: harmless README change from uvzz.
